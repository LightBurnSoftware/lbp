# SPEC.H

This document is meant to accompany the `spec.h` header and provide a guide for common `lbp` workflows.

## Overview
LBP is a transport-agnostic command-and-response binary protocol for controlling laser cutters and engravers.

LBP is also a work-in-progress. Some functionality has not yet been implemented, and the structure of some messages and workflows is still to be determined. Feedback and commentary is welcome.

LBP is intended to function over a variety of different transport layers, e.g. serial, TCP, websocket, etc. This specification assumes that the transport layer will deliver LBP messages quickly, reliably, and in the correct order.

## Message Structure

```
+--------------+----------------+---------+------+-----------+----------+
| Magic        | Transaction ID | Command | Size | Arguments | Checksum |
| [4B]: "DRGN" | [2B]           | [2B]    | [2B] | [Size B]  | [2B]     |
+--------------+----------------+---------+------+-----------+----------+
 \____________ header (10 bytes) _______________/
```

- **Magic (4 bytes):** The 4-byte sequence `0x4452474E`, which is the ASCII encoding of `DRGN` (short for "dragon").
- **Transaction ID (2 bytes):** A 16-bit unsigned integer that pairs a request with its response. `0` means "no transaction ID". See [Transactions](#transactions).
- **Command (2 bytes):** The 16-bit command code. See `spec.h`.
- **Size (2 bytes):** A 16-bit unsigned integer encoding the size, in bytes, of the **Arguments** that immediately follow it. It may be `0`, and must not exceed `size_file_args`.
- **Arguments ("Size" bytes):** The command's argument data, if any.
- **Checksum (2 bytes):** A CRC-16 computed over the **Transaction ID, Command, Size, and Arguments** fields, in that order (everything after the Magic). The reference implementation is `lbp/src/checksum.cpp`.

A message without arguments is therefore 12 bytes long. The largest permitted message is `size_file_msg` (512 bytes), which leaves room for 500 bytes of arguments.

**IMPORTANT:** All multi-byte fields are encoded in **Big-Endian Format**. (Helper functions are provided in `lbp/beio.h`)

See the `spec.h` header file for message dimension constants, command code definitions, and argument information.

## Simple Workflows

At a high level, LBP works as a command-and-response protocol:

1. **LightBurn sends commands.** These are compact, structured binary messages — instructions like "move to this position," "set laser power," "start a job," or "report your current state."

2. **The controller executes them and responds.** The manufacturer's firmware receives each message, interprets the command, carries out the operation on the hardware, and responds to LightBurn with another message. This response always contains the same command code **and the same Transaction ID** as the request, along with optional arguments in the case of a query.

In the case of commands that result in long-running operations, the firmware's response is an **acknowledgement** of the request.
It **begins** the operation and responds to the command **immediately** - **not** at the conclusion of the operation.

### Handshake

The Handshake confirms communication between LightBurn and the firmware, and exchanges the protocol version each side speaks.

**LightBurn Sends:**

```
+--------------+-------+-------+-------+-----------+----------+
| Magic        | TxID  | Cmd   | Size  | Arguments | Checksum |
| 44 52 47 4e  | 00 01 | 01 b8 | 00 02 | 00 0a     | 06 cb    |
+--------------+-------+-------+-------+-----------+----------+
```

The command is `cmd_handshake` (`01 b8`), and its 2-byte argument is LightBurn's protocol version, `0x000A` (0.10). LightBurn has assigned this request Transaction ID `1`.

**Firmware Responds:**

```
+--------------+-------+-------+-------+-----------+----------+
| Magic        | TxID  | Cmd   | Size  | Arguments | Checksum |
| 44 52 47 4e  | 00 01 | 01 b8 | 00 02 | 00 0a     | 06 cb    |
+--------------+-------+-------+-------+-----------+----------+
```

The firmware responds with the same command code and Transaction ID, followed by the protocol version **the firmware** speaks. Here both sides speak 0.10, so the response happens to be identical to the request.

#### Protocol Version

| Command          | Request Arguments            | Response Arguments            | Argument Size |
|------------------|------------------------------|-------------------------------|---------------|
| `cmd_handshake`  | uint16 LightBurn's version   | uint16 firmware's version     | 2             |

- The version is a 16-bit value: the **upper byte is the major** version and the **lower byte is the minor** version. `0x000A` is version 0.10; `0x0102` would be 1.2. The current version is `protocol_version` in `spec.h`.
- The firmware must **always** respond to a handshake with its own version, even if LightBurn's version differs. LightBurn decides whether the two are compatible, so a mismatch can be reported to the user clearly instead of appearing as a timeout.
- Compatibility (see `lbp/version.h`): major versions must match. Before 1.0, minor versions must match too, since any 0.x release may contain breaking changes. From 1.0 on, minor versions only add functionality, and LightBurn will not send commands that the firmware's minor version does not support.
- The handshake has no side effects and may be sent at any time.

### Position Query

Here we use the command code `cmd_pos_x`, defined in `lbp/spec.h`, to ask for the current x position of the laser in micrometers. This request has Transaction ID `42` (`0x002a`):

**LightBurn Sends:**

```
+--------------+-------+-------+-------+----------+
| Magic        | TxID  | Cmd   | Size  | Checksum |
| 44 52 47 4e  | 00 2a | 81 01 | 00 00 | b0 bf    |
+--------------+-------+-------+-------+----------+
```

**Firmware Responds:**

```
+--------------+-------+-------+-------+-------------+----------+
| Magic        | TxID  | Cmd   | Size  | Arguments   | Checksum |
| 44 52 47 4e  | 00 2a | 81 01 | 00 04 | 00 00 4e 20 | 75 9d    |
+--------------+-------+-------+-------+-------------+----------+
```

Our laser's x-axis position is 20 mm. The response carries the same command (`cmd_pos_x`: `81 01`) and Transaction ID as the request, and a single 4-byte argument `0x00004e20`, which is 20,000 micrometers. Size is therefore 4.

## Transactions

**Note**: Transaction IDs were introduced in `v0.9`

The Transaction ID lets LightBurn match each response to the request that caused it.

### Rules for LightBurn
- LightBurn assigns Transaction IDs. They are opaque to the firmware: it must not interpret them beyond the rules below.
- IDs are assigned when a request is created, incrementing by one for each new request and wrapping from `0xFFFF` back to `1`. `0` is never assigned.
- If LightBurn sends a request again because it did not receive a reply (for example, after a timeout), it re-sends it with the **same** Transaction ID.
- As of this version, LightBurn only re-sends requests that are safe to repeat: queries, and file chunks (`cmd_file_chunk`), which carry their offset. It never re-sends a request whose side effects may already have happened.
- A new attempt after a `cmd_nack` is a new request, with a new Transaction ID.
- Consecutive distinct requests therefore always have distinct Transaction IDs.
- The first request LightBurn sends on every new connection is `cmd_handshake`. Because the handshake has no side effects, it is harmless if the firmware mistakes it for a repeat of a request from a previous connection that happened to have the same ID.
- LightBurn never sends Transaction ID `0` over a connection. Only messages inside job files carry Transaction ID `0`.
- Messages written into job files always have Transaction ID `0`.

### Rules for the Firmware
- **Transaction ID `0` from the connection is ignored.** LightBurn never sends it, so a message with Transaction ID `0` that
  arrives over the connection is either noise or a message from *inside* a `cmd_file_chunk` (a job file is itself a list of
  messages) that the parser found after losing sync on a corrupted message. The firmware must discard it: not execute it, not respond to it, and not NACK it.
- **Responses:** When responding to a request, the firmware must copy the request's Transaction ID into the response unchanged.
- **Behavior does not otherwise depend on the ID:** Apart from repeated requests (below), whether and how the firmware responds to a command depends only on the command.
- **Unsolicited messages:** Messages the firmware originates on its own, rather than in response to a request, must have Transaction ID `0`.
- **Job files:** Transaction IDs of messages read from a job file must be ignored. Job file commands are executed, not responded to.
- **Repeated requests:** A request with the same Transaction ID and the same command code as the previous request is LightBurn
  sending it again because it did not receive a reply. The firmware may answer it again without acting on it, or handle it as a
  new request. Either is correct for the requests LightBurn repeats (see [Rules for LightBurn](#rules-for-lightburn)), with one exception:
  firmware that appends file chunks in arrival order instead of writing them at their offset should answer a repeated `cmd_file_chunk`
  without writing it again, or the transfer will fail its CRC check.
- **`cmd_nack` means nothing happened:** The firmware must only send `cmd_nack` for a request it did not act on at all.

**Note**
message.h contains the helper function `responseTo(...)` to assist firmware authors in adopting this change.

### Unsolicited Messages
The firmware may send messages that are not responses to any request, at any time. These always carry Transaction ID `0`, and LightBurn never responds to them.
LightBurn must ignore any unsolicited message whose command it does not recognize. This allows future versions of LBP to add new notifications without breaking existing LightBurn versions.

Currently, the only unsolicited message is `cmd_event` (see [Events](#events)).

## Events
The firmware reports things that *happen* with `cmd_event`, sent unsolicited (Transaction ID `0`).

| Command     | Arguments                                   | Arg Size |
|-------------|---------------------------------------------|----------|
| `cmd_event` | uint8 kind, uint16 code, uint32 detail       | 7        |

| Kind            | Value  | Meaning | `code` | `detail` |
|-----------------|--------|---------|--------|----------|
| `event_fault`   | `0x01` | The machine can't operate until the fault is cleared. `state_fault` is set until then (see [Faults](#faults)). | `err_*` reason | Context (e.g. which axis), or 0 |
| `event_warning` | `0x02` | Something is wrong, but the machine is still operable (e.g. a source temperature warning). | Warning code | Context, or 0 |
| `event_input`   | `0x03` | An operator input happened. | `input_start`, `input_frame`, or `input_stop` | 0 |
| `event_result`  | `0x04` | A long-running request has finished. | `0` on success, otherwise an `err_*` code (`err_canceled` if it was stopped) | Transaction ID of the original request |
| `event_job_progress` | `0x05` | Progress of a job running from a file (see [Job Progress](#job-progress)). | `progress_*`: the unit | The progress, in that unit |

`0` is not a valid kind. LightBurn ignores events of a kind it does not recognize, and handles unrecognized codes within a known kind
generically (for example, by showing an unknown fault to the user).

**Events are notifications, not the source of truth.** They are never acknowledged or retried, so one may be lost.
Anything LightBurn must not miss is also reflected in the state flags (see [Machine State](#machine-state)), and if an event and the
state flags ever disagree, the state flags win.

**Conditions vs. happenings.** A condition that is true or false right now (the door is open, the pedal is held) is a state flag.
Something that happens at a moment (the pedal was pressed, homing finished) is an event. A pedal tap between two state queries
would be missed, so LightBurn acts on `event_input`, not on `state_pedal_down`.

**Results.** The firmware sends `event_result` only after it has sent the response to the original request, and only for long-running
requests (such as homing, focusing, and executing a job), never for each move within a job. Requests with Transaction ID `0` (including
commands in a job file) cannot be matched to a result.

**Job results.** A job started by `cmd_execute` reports how it ended with `event_result`, `detail` = the `cmd_execute`'s Transaction ID:
`0` when it ran to the end, `err_canceled` when stopped (`cmd_stop` or an operator stop), or `err_fault` when a fault ended it.
A job the machine started on its own (for example from a foot pedal or its panel) has no request, so its `event_result` carries
`detail` `0`. LightBurn never uses Transaction ID `0` for a request, so this can't be mistaken for one of its own.
The job's final `event_job_progress` comes first (see [Job Progress](#job-progress)).

The firmware should debounce inputs and limit repeated events, so that a flapping switch cannot flood the connection.

### Job Progress
While a job runs from a file (`cmd_execute`), the firmware reports how far it has got with `event_job_progress`.
`code` names the unit of `detail`:

| Code | Value | `detail` |
|------|-------|----------|
| `progress_bytes_executed` | `0x0001` | The number of bytes of the job file whose messages have **finished** executing. While a message runs, this is that message's starting offset in the file; when the job finishes, it is the file size. |

`0` is not a valid progress unit. More units may be added; LightBurn ignores units it doesn't recognize. A firmware sends one unit.

- **Executed, not read.** Firmware reads ahead into its command buffer; progress must count what has run, not what has been
  parsed. The simplest way: when a message is taken from the buffer to run, report the file offset it came from.
  `lbp::Parser::messageOffset()` gives each message's offset when the parser is fed the file from its first byte.
- **How often:** at most every 250 ms, and only when the value has changed; at least every 2 seconds while the job runs;
  and once more when the job ends, before its `event_result`: the file size if it ran to the end, or where it stopped.
- **Only for jobs run from a file.** Streamed jobs are not yet implemented, but when they are, LightBurn will track those itself.

LightBurn knows the file's size (it sent `cmd_file_begin`), so it can use this event to show approximate job progress in the application.

## Errors

When the firmware cannot carry out a request, it responds with `cmd_nack` **instead of** the normal response.can use this event to show approximate job progress in the application.

| Command    | Arguments                                                | Arg Size |
|------------|----------------------------------------------------------|----------|
| `cmd_nack` | uint16 rejected command, uint16 error code, uint32 detail | 8        |

- The `cmd_nack` carries the **Transaction ID of the rejected request**, so LightBurn can match it like any other response.
- The **rejected command** is the command code of the request being rejected.
- The **error code** is one of the `err_*` values in `spec.h`.
- The **detail** is defined per error code (see below), and is `0` if unused.
- A `cmd_nack` means the firmware did **not** act on the request at all. LightBurn may send the request again later, as a new request with a new Transaction ID.

For example, a `cmd_jog_to_xy` request with Transaction ID `7` that carries only 4 bytes of arguments (instead of the expected 8) is rejected with `err_invalid_length`, with the expected size as detail:

```
+--------------+-------+-------+-------+-------------------------------+----------+
| Magic        | TxID  | Cmd   | Size  | Arguments                     | Checksum |
| 44 52 47 4e  | 00 07 | 0b ad | 00 08 | 67 03  01 02  00 00 00 08     | 94 fd    |
+--------------+-------+-------+-------+-------------------------------+----------+
```

### Messages that can't be rejected
A `cmd_nack` can only be sent for a message that arrived intact, because it must carry that message's Transaction ID.
A message with a bad checksum or an invalid size is **dropped silently**: its Transaction ID may be the corrupted part.
LightBurn will time out. It re-sends the request with the same Transaction ID only if the request is safe to repeat (see [Rules for LightBurn](#rules-for-lightburn)); otherwise it treats the timeout as a failure.

Commands read from a job file are not responded to, so they cannot be rejected with `cmd_nack` either.

### Error Codes
Codes are loosely grouped by their upper byte: `0x01xx` for problems with the request itself, `0x02xx` for conditions on the machine, and `0x04xx` for files.
More categories and codes are expected in future versions.

| Code | Name | Meaning | Detail |
|------|------|---------|--------|
| `0x0101` | `err_invalid_cmd`    | The command code is not recognized or not implemented by this firmware. Retrying will not help. | 0 |
| `0x0102` | `err_invalid_length` | The argument size is wrong for this command. | Expected argument size |
| `0x0103` | `err_invalid_arg`    | An argument value is invalid or out of range. | Index of the bad argument (0-based) |
| `0x0201` | `err_buffer_full`    | The command buffer is full; retry shortly. | 0 |
| `0x0202` | `err_wrong_state`    | A recognized command that is not allowed in the current state (e.g. `cmd_continue` when not paused, `cmd_execute` with no file loaded). | `state_*` flags |
| `0x0203` | `err_fault`          | Refused because a fault is active (see `state_fault`). | 0 |
| `0x0204` | `err_canceled`       | Stopped (by `cmd_stop` or an operator stop) before it finished. Used in `event_result`. | 0 |
| `0x0401` | `err_storage_full`   | Not enough space for the file. | 0 |
| `0x0402` | `err_transfer`       | `cmd_file_chunk` or `cmd_file_end` without a `cmd_file_begin`, or a chunk that would end past the file's declared size. | The declared size, or 0 |
| `0x0403` | `err_invalid_file`   | The received file failed validation: its CRC-32 doesn't match `cmd_file_end`, its length doesn't match its header, or its contents are malformed. | 0 |
| `0x0404` | `err_invalid_header` | The received file's header is not recognized or not supported: wrong magic, unsupported version, or values this machine can never accept. | Byte offset of the offending header field |
| `0xFFFF` | `err_unknown`        | Catch-all. | 0 |

**Note**
message.h contains the helper function `nackTo(...)` to assist firmware authors in adopting this change.

## Command Code Design
LBP command codes are unsigned 16-bit integers. We do not require all 65,536 possible values,
so we take advantage of the large address space for organization and readability.

We assume that most humans who need to read LBP code will do so while programming or debugging and will
thus mostly interact with LBP as hexadecimal codes.

Thus, we break the 16 bits of a command code into four 4-bit "nibbles" and compose command codes from
readable combinations thereof.

### Most-Significant Nibble Codes
The most significant nibble (**MSN**) represents the broad command category.

The following three nibbles can also be used to narrow down command category,
enabling the construction of commands by bitwise-OR operations.

The purpose of this compositional approach is two-fold:
1. To aid in readability when visually examining LBP data in a binary or hex viewer.
2. To make the protocol easier and more fun to design.

#### MSN Categories
- `0x0000`: Fundamentals - beginnings, endings, basics.
- `0x1000`: Laser commands (1 = "L", for "Laser")
- `0x2000`: Unused
- `0x3000`: Unused
- `0x4000`: Files and File System
- `0x5000`: Non-persistent Settings (5 = "S", for "Settings")
- `0x6000`: Movement commands (6 = "G", for "Go")
- `0x7000`: Tool commands (7 = "T", for "Tool")
- `0x8000`: Observable State (8 rhymes with "State")
- `0x9000`: Unused
- `0xA000`: Unused
- `0xB000`: Unused
- `0xC000`: Common Configuration (C for "Configuration")
- `0xD000`: Reserved for Vender-specific Configuration
- `0xE000`: Reserved for Extended Future Capabilities
- `0xF000`: Unused

### Axis flags
Classic flag-based composition isn't always appropriate, but in the cases of positional axes it makes a lot of sense for readability.
When appropriate, the LSB (least significant byte) of certain commands may consist of:
- `0x0001`: X Axis
- `0x0002`: Y Axis
- `0x0004`: Z Axis
- `0x0008`: A Axis
- `0x0010`: B Axis
- `0x0020`: C Axis
- `0x0040`: U Axis
- `0x0080`: V Axis

or some bitwise-OR combinations thereof.

#### Notes on Axes
Most laser engravers will have at maximum three or four degrees of freedom.
However, some fancier machines may have "flying galvonometer" operations, or specialized rotary or feed mechanisms.
Thus we reserve 8 axis flags, enabling terse yet expressive commands for simultaneous movements via bitwise flag
combinations, with reasonable headroom for the future.
Generally speaking, we expect most machines to use X,Y,Z, and possibly either A or U:
XYZ for primary positional control, and either A for rotary or U for feed.

We expect XYZABC configurations to be utilized for true 6-axis positioning, such as flying galvonometer systems.

We plan in the near future for all axes to be configurable, including what units they take positions in.
For now, all axes are expected to use micrometers.

### Composition Example:
Consider the command `cmd_cut_abs_xy` ("Move to absolute X and Y position while cutting"):

`0x6B03` is composed of:
- `0x6000`: MSN for "movement."
- `0x0B00`: Indicates an "absolute cut" move (within the "movement" category).
- `0x0003`: Flags for both X and Y axes are set.

Put together, a developer inspecting LBP messages on the wire can read this quite easily.

## Moving the Laser
LBP provides many categories of movement commands. This is to give the firmware **context** for the movement.
The first broad categorical distinction is whether the move is an "operator" move or a "programmed" move.

- **Operator** moves originate outside the context of a programmed job. The user is pressing buttons or other controls
in LightBurn to move the laser in real time.
- **Programmed** moves occur in the context of a job.

Within these categories are further distinctions. Both **operator** and **programmed** moves may be either **absolute** or **relative**,
with **operator** moves also having the option of being **continuous**. **Programmed** moves provide additional context of **cut** vs **travel**,
which will turn configured lasers on or off and may effect how the firmware plans the movement.
In addition, the **homing** is considered an **operator** move.

So, all together, we have:

**Operator**
- **home**: move the laser to its **home** position on any or all axes.
- **jog start**: start a continuous movement on a particular axis.
- **jog stop**: stop a continuous movement on a particular axis.
- **jog step**: step the laser by a certain distance from its current position. Think of this as a "relative operator move."
- **jog_to**: move the laser directly to a certain absolute position. Think of this as an "absolute operator move."

**Programmed**:
- **relative travel**: move the laser a specified distance from its current position. **Turns off the laser(s)**.
- **absolute travel**: move the laser to a specific position (relative to the origin set by `cmd_cut_from`). **Turns off the laser(s)**.
- **relative cut**: move the laser a specified distance from its current position. **Turns on the enabled laser(s)**.
- **absolute cut**: move the laser to a specific position (relative to the origin set by `cmd_cut_from`). **Turns on the enabled laser(s).**
- **dwell**: perform no movement for a specified number of microseconds.

**IMPORTANT: New to v0.10**. Cut moves now also turn on previously enabled and configured lasers. Travel moves now turn off these lasers.

#### Moves and the Laser
Each laser is either **lit** or **dark**. Moves decide this, so the firmware never needs to look ahead:

1. A **cut** move lights every enabled laser (see `cmd_laser_enable`) when it starts. Lasers already lit stay lit.
2. A **travel** move, on any axis, darkens every laser before it starts.
3. **Operator** moves (jog, go-to, home) never fire: darken every laser before they start.
4. `cmd_laser_on` lights the laser it names, if that laser is enabled; `cmd_laser_off` and `cmd_laser_disable` darken the laser they name.
5. `cmd_stop` darkens every laser immediately (see "Executing a Job").
6. Anything else (a dwell, a settings change, the end of a job or frame) leaves the lasers as they are. A dwell straight after a cut is lit.

`cmd_laser_on/off` are only needed to fire **in place**, without moving: dots, and piercing at the start or end of a shape.

### Movement Speed
There are three families of speed command, one for each kind of move:

| Family       | Commands               | Governs                                                    | Galvo meaning |
|--------------|------------------------|------------------------------------------------------------|---------------|
| Cut speed    | `cmd_cut_speed_*`      | programmed cut moves (`cmd_cut_*`)                         | mark speed    |
| Travel speed | `cmd_travel_speed_*`   | programmed travel moves (`cmd_travel_*`)                   | jump speed    |
| Jog speed    | `cmd_jog_speed_*`      | operator moves (`cmd_jog_start_*`, `cmd_jog_step_*`, `cmd_jog_to_*`) | —   |

Each family's command code mirrors the code of the moves it governs: cut speeds are `0x5Axx` (cut moves are `0x6Axx`/`0x6Bxx`),
travel speeds are `0x58xx` (travel moves are `0x68xx`/`0x69xx`), and jog speeds are `0x56xx` (jog moves are `0x66xx`/`0x67xx`).
The low byte carries axis flags, as for movement commands.

Every speed command takes a single int32 argument: the speed in axis units per second (micrometers/second for linear axes),
whatever axis flags the command carries.

- Each speed is **sticky**: it applies to every following move of its kind until it is changed. Setting one family never
  changes another, so a jog never disturbs the speed of a job's cuts, and a travel speed never changes the cut speed.
- If a speed has not been set since the last power cycle, the firmware uses its configured default for that kind of move.
- **Homing** ignores all speed commands. Each axis homes at its configured home speed (`cfg_*_home_speed`).

The table below lists the cut-speed commands. The travel and jog families define the same set of axis combinations,
with `travel` or `jog` in place of `cut`.

| Command           | Arguments (speed in axis units / second)  | Arg Size       |
|-------------------|-------------------------------------------|----------------|
| `cmd_cut_speed_xy`| int32 movement speed in the xy plane      | 4              |
| `cmd_cut_speed_x` | int32 movement speed along the x axis*    | 4              |
| `cmd_cut_speed_y` | int32 movement speed along the y axis*    | 4              |
| `cmd_cut_speed_z` | int32 movement speed along the z axis     | 4              |
| `cmd_cut_speed_a` | int32 movement speed along the a axis     | 4              |
| `cmd_cut_speed_b` | int32 movement speed along the b axis     | 4              |
| `cmd_cut_speed_c` | int32 movement speed along the c axis     | 4              |
| `cmd_cut_speed_u` | int32 movement speed along the u axis     | 4              |
| `cmd_cut_speed_v` | int32 movement speed along the v axis     | 4              |
| `cmd_cut_speed_ab`| int32 movement speed in the ab plane      | 4              |

\* The single-axis x and y commands are provided for machines that cannot move diagonally,
or whose x and y axis movement mechanisms meaningfully differ.

### Movement Commands
Movement commands are composed of valid movement categories in the MSB and bitwise combinations of axis flags in the LSB.
Common commands will be listed in the tables below, but any such combination is a valid command according to the specification.

A movement command will have one 32-bit integer argument for each axis flag that is set in the command lsb, in the following order:
`x`, `y`, `z`, `a`, `b`, `c`, `u`, `v`.

For example the command `0x6B41` would have two 32-bit arguments - X position followed by U position.
In practice, such unusual commands would be vanishingly unlikely to originate from Lightburn, but are valid for the purposes of this specification.

See the tables below for examples of typical movement commands. The tables are not exhaustive, but should cover common cases.

#### TODO: Axis unit configuration
A, B, C are conventionally rotational axes. A design decision must be made about what units to send along.

### Operator Movements
These commands are expected to originate from a movement panel in the user interface. The user is issuing movement commands to the machine live
and expects the machine to respond in real time.

#### Movement Command Response
The firmware responds to all operator movement commands upon receipt with a message consisting of the
same command and no arguments. For example, the response to a `cmd_jog_to_xy` message is:

| Command           | Arguments | Arg Size       |
|-------------------|-----------|----------------|
| `cmd_jog_to_xy`   | None      | 0              |

This response is sent immediately upon receipt of the command, before the move completes.
If the firmware cannot perform the move at all (for example, because a fault is active),
it responds with `cmd_nack` instead. See [Errors](#errors).
The firmware is not required to send any positional update upon move completion.

#### Go To (Absolute Operator Move)
Go To commands move the laser to the specified position along the command's indicated axis.
Each command includes one 32-bit integer argument corresponding to the desired axis position in micrometers.

| Command           | Arguments (positions in axis units)  | Arg Size       |
|-------------------|--------------------------------------|----------------|
| `cmd_jog_to_x`    | int32 X                              | 4              |
| `cmd_jog_to_y`    | int32 Y                              | 4              |
| `cmd_jog_to_z`    | int32 Z                              | 4              |
| `cmd_jog_to_a`    | int32 A                              | 4              |
| `cmd_jog_to_b`    | int32 B                              | 4              |
| `cmd_jog_to_c`    | int32 C                              | 4              |
| `cmd_jog_to_u`    | int32 U                              | 4              |
| `cmd_jog_to_v`    | int32 V                              | 4              |
| `cmd_jog_to_xy`   | int32 X, int32 Y                     | 8              |
| `cmd_jog_to_xyz`  | int32 X, int32 Y, int32 Z            | 12             |
| `cmd_jog_to_xyza` | int32 X, int32 Y, int32 Z, int32 A   | 16             |
| `cmd_jog_to_abc`  | int32 A, int32 B, int32 C            | 12             |

**Note**: Go To command coordinates are to be interpreted relative to the machine's absolute zero.

#### Jog Step (Relative Operator Move)
Jog Step commands are named such in order to be familiar to machine operators. They are really
just relative operator moves. Thus, the argument is to be one 32-bit argument per indicated axis
representing the distance to move from the current location along that axis.
Usually the operator will jog only one axis at a time, but if your device allows planar motion then
Lightburn will expose those commands.

| Command          | Arguments (distances in axis units) | Arg Size       |
|------------------|-------------------------------------|----------------|
| `cmd_jog_step_x` | int32 X                             | 4              |
| `cmd_jog_step_y` | int32 Y                             | 4              |
| `cmd_jog_step_z` | int32 Z                             | 4              |
| `cmd_jog_step_a` | int32 A                             | 4              |
| `cmd_jog_step_b` | int32 B                             | 4              |
| `cmd_jog_step_c` | int32 C                             | 4              |
| `cmd_jog_step_u` | int32 U                             | 4              |
| `cmd_jog_step_v` | int32 V                             | 4              |
| `cmd_jog_step_xy`| int32 X, int32 Y                    | 8              |

#### Jog Start/Stop (Continuous Operator Move)
Continuous movements are different from Absolute (Goto) or Relative (Jog Step) moves in that they have no distance or positional arguments.
In fact, they have **no arguments at all**. They consist simply of "start" or "stop" commands for movement along a specified axis.

Upon receipt of a "start" command, the firmware is expected to start moving the laser along the axis and direction encoded in the command.
The firmware is expected to continue moving the laser until either the respective "stop" command is received, a higher-priority
or contradictory command is received, or a fault occurs (such as contact with a machine boundary).

**NOTE** Jog keep-alive functionality is planned for the next version, but not yet implemented.

| Command               | Arg Size       | Description                            |
|-----------------------|----------------|----------------------------------------|
| `cmd_jog_start_pos_x` | 0              | Start moving along the positive X axis |
| `cmd_jog_stop_pos_x`  | 0              | Stop moving along the positive X axis  |
| `cmd_jog_start_neg_x` | 0              | Start moving along the negative X axis |
| `cmd_jog_stop_neg_x`  | 0              | Stop moving along the negative X axis  |
| `cmd_jog_start_pos_y` | 0              | Start moving along the positive Y axis |
| `cmd_jog_stop_pos_y`  | 0              | Stop moving along the positive Y axis  |
| `cmd_jog_start_neg_y` | 0              | Start moving along the negative Y axis |
| `cmd_jog_stop_neg_y`  | 0              | Stop moving along the negative Y axis  |
| `cmd_jog_start_pos_z` | 0              | Start moving along the positive Z axis |
| `cmd_jog_stop_pos_z`  | 0              | Stop moving along the positive Z axis  |
| `cmd_jog_start_neg_z` | 0              | Start moving along the negative Z axis |
| `cmd_jog_stop_neg_z`  | 0              | Stop moving along the negative Z axis  |
| `cmd_jog_start_pos_a` | 0              | Start moving along the positive A axis |
| `cmd_jog_stop_pos_a`  | 0              | Stop moving along the positive A axis  |
| `cmd_jog_start_neg_a` | 0              | Start moving along the negative A axis |
| `cmd_jog_stop_neg_a`  | 0              | Stop moving along the negative A axis  |
| `cmd_jog_start_pos_b` | 0              | Start moving along the positive B axis |
| `cmd_jog_stop_pos_b`  | 0              | Stop moving along the positive B axis  |
| `cmd_jog_start_neg_b` | 0              | Start moving along the negative B axis |
| `cmd_jog_stop_neg_b`  | 0              | Stop moving along the negative B axis  |
| `cmd_jog_start_pos_c` | 0              | Start moving along the positive C axis |
| `cmd_jog_stop_pos_c`  | 0              | Stop moving along the positive C axis  |
| `cmd_jog_start_neg_c` | 0              | Start moving along the negative C axis |
| `cmd_jog_stop_neg_c`  | 0              | Stop moving along the negative C axis  |
| `cmd_jog_start_pos_u` | 0              | Start moving along the positive U axis |
| `cmd_jog_stop_pos_u`  | 0              | Stop moving along the positive U axis  |
| `cmd_jog_start_neg_u` | 0              | Start moving along the negative U axis |
| `cmd_jog_stop_neg_u`  | 0              | Stop moving along the negative U axis  |
| `cmd_jog_start_pos_v` | 0              | Start moving along the positive V axis |
| `cmd_jog_stop_pos_v`  | 0              | Stop moving along the positive V axis  |
| `cmd_jog_start_neg_v` | 0              | Start moving along the negative V axis |
| `cmd_jog_stop_neg_v`  | 0              | Stop moving along the negative V axis  |

This specification neither forbids nor requires the capability for simultaneous axis jogging -
it simply provides the command definitions.
If the user sends `cmd_jog_start_pos_x` immediately followed by `cmd_jog_start_pos_y`, and
your hardware is capable of said movement, we leave the resulting behaviour to your discretion.
It is reasonable to either cancel the X jog and begin a Y Jog, begin jogging diagonally, or cancel both requests.

### Programmed Movements
These commands are expected to appear in the context of an cutting/engraving job.

#### Cut
**Cut** commands are programmed moves that fire the laser: every enabled laser is lit for the move (see "Moves and the Laser").
Cut commands can be either relative or absolute. The following tables list the most probably examples of cut commands.

#### Absolute Cut
| Command               | Arguments (positions in axis units) | Arg Size       |
|-----------------------|-------------------------------------|----------------|
| `cmd_cut_abs_x`       | int32 X                             | 4              |
| `cmd_cut_abs_y`       | int32 Y                             | 4              |
| `cmd_cut_abs_a`       | int32 A                             | 4              |
| `cmd_cut_abs_b`       | int32 B                             | 4              |
| `cmd_cut_abs_xy`      | int32 X, int32 Y                    | 8              |
| `cmd_cut_abs_ab`      | int32 A, int32 B                    | 8              |

Absolute moves in X and Y have the option to be sent relative to a specified origin.
This origin is set with the command `cmd_cut_from` and should be set as part of the **Job Header** (see below).

#### Relative Cut
Just like Jog Step, Relative Cut move commands move the laser by a specified distance (or **delta**) from its previous position at the start of the move.
Each command includes one 32-bit integer argument corresponding to the desired axis delta in micrometers.

| Command               | Arguments (distances in axis units ) | Arg Size       |
|-----------------------|--------------------------------------|----------------|
| `cmd_cut_rel_x`       | int32 X                              | 4              |
| `cmd_cut_rel_y`       | int32 Y                              | 4              |
| `cmd_cut_rel_a`       | int32 A                              | 4              |
| `cmd_cut_rel_b`       | int32 B                              | 4              |
| `cmd_cut_rel_xy`      | int32 X, int32 Y                     | 8              |
| `cmd_cut_rel_ab`      | int32 A, int32 B                     | 8              |

#### Travel
**Travel** commands (also known as "rapid" moves, or "jumps" on a galvo) are programmed moves that never fire the laser:
every laser is darkened before the move starts. Travel moves are expected to be faster than cuts.

#### Absolute Travel
Just like Absolute Cuts, Absolute Travel arguments are axis positions **relative to the job origin**.
Job Origin is set in the Job Header using the `cmd_cut_from` message.

| Command                 | Arguments (positions in axis units)                   | Arg Size       |
|-------------------------|-------------------------------------------------------|----------------|
| `cmd_travel_abs_x`      | int32 X                                               | 4              |
| `cmd_travel_abs_y`      | int32 Y                                               | 4              |
| `cmd_travel_abs_z`      | int32 Z                                               | 4              |
| `cmd_travel_abs_a`      | int32 A                                               | 4              |
| `cmd_travel_abs_b`      | int32 B                                               | 4              |
| `cmd_travel_abs_c`      | int32 C                                               | 4              |
| `cmd_travel_abs_u`      | int32 U                                               | 4              |
| `cmd_travel_abs_v`      | int32 V                                               | 4              |
| `cmd_travel_abs_xy`     | int32 X, int32 Y                                      | 8              |
| `cmd_travel_abs_xyz`    | int32 X, int32 Y, int32 Z                             | 12             |
| `cmd_travel_abs_xyza`   | int32 X, int32 Y, int32 Z, int32 A                    | 16             |
| `cmd_travel_abs_xyzu`   | int32 X, int32 Y, int32 Z, int32 U                    | 16             |
| `cmd_travel_abs_xyzabc` | int32 X, int32 Y, int32 Z, int32 A, int32 B, int32 C  | 24             |

#### Relative Travel
| Command                 | Arguments (distances in axis units)                   | Arg Size       |
|-------------------------|-------------------------------------------------------|----------------|
| `cmd_travel_rel_x`      | int32 X                                               | 4              |
| `cmd_travel_rel_y`      | int32 Y                                               | 4              |
| `cmd_travel_rel_z`      | int32 Z                                               | 4              |
| `cmd_travel_rel_a`      | int32 A                                               | 4              |
| `cmd_travel_rel_b`      | int32 B                                               | 4              |
| `cmd_travel_rel_c`      | int32 C                                               | 4              |
| `cmd_travel_rel_u`      | int32 U                                               | 4              |
| `cmd_travel_rel_v`      | int32 V                                               | 4              |
| `cmd_travel_rel_xy`     | int32 X, int32 Y                                      | 8              |
| `cmd_travel_rel_xyz`    | int32 X, int32 Y, int32 Z                             | 12             |
| `cmd_travel_rel_xyza`   | int32 X, int32 Y, int32 Z, int32 A                    | 16             |
| `cmd_travel_rel_xyzu`   | int32 X, int32 Y, int32 Z, int32 U                    | 16             |
| `cmd_travel_rel_xyzabc` | int32 X, int32 Y, int32 Z, int32 A, int32 B, int32 C  | 24             |

#### Dwell
While not technically a "movement", "dwell" commands the laser to remain in place for a specified number of microseconds.
This can occur whether the laser is on or off.

| Command     | Arguments (code)   | Arg Size       |
|-------------|--------------------|----------------|
| `cmd_dwell` | int32 microseconds | 4              |

## Controlling the Laser
Your machine may have more than one laser tube. All laser control commands have 1-byte laser index argument
in addition to any respective numerical arguments. This index is `0`-based, with index `0` corresponding to the first laser,
`1` to the second, etc.

A laser command whose index names a laser the machine doesn't have is refused with `cmd_nack` and `err_invalid_arg`
(detail `0`, the index argument). Whether a laser exists never changes, so this can be checked when the command arrives.

| Command               | Arguments                                  | Arg Size       |
|-----------------------|--------------------------------------------|----------------|
| `cmd_laser_enable`    | uint8 laser index                          | 1              |
| `cmd_laser_disable`   | uint8 laser index                          | 1              |
| `cmd_laser_power_max` | uint8 laser index, uint16 max power (%)*   | 3              |
| `cmd_laser_power_min` | uint8 laser index, uint16 min power (%)*   | 3              |
| `cmd_laser_freq`      | uint8 laser index, int32 PWM frequency (Hz)| 5              |

These laser settings are expected to persist until the respective commands are sent again.

### Percentages in LBP
All percentages in LBP are represented as unsigned 16-bit integer arguments, where each integer value is 1/65535 of 100%, or 1/655.35 %.
For example, 100% is represented as `65535`, 50% as `32768`, and 1% as `655`.
Configuration values (`cfg_*`) use the same scale in their `int32` argument; factors that can exceed 100% (acceleration, speed) go above `65535`.

### Enabling Laser Tubes
Before embarking on a cut, LB will send `cmd_laser_enable` (and possibly `cmd_laser_disable`) messages
to select which lasers the following cut moves fire. Disabling a lit laser also darkens it.
Any number of lasers may be enabled at once; a cut move then fires all of them together.

### Laser Power
Laser power for a cut is sent as a percentage of the laser's configured maximum output power.
The minimum and maximum output power for each laser involved in a cut should be sent before turning the laser on and moving.

### Laser Frequency (PWM)
In addition to power, it is also necessary to set the laser's PWM frequency. This is given in int32 Hz.

### Firing in Place
Cut moves fire the enabled lasers, and travel moves darken them, so ordinary cuts need no on/off commands.
To fire **without moving**, LightBurn uses `cmd_laser_on` and `cmd_laser_off`:

| Command         | Arguments        | Arg Size       |
|-----------------|------------------|----------------|
| `cmd_laser_on`  | uint8 laser index | 1              |
| `cmd_laser_off` | uint8 laser index | 1              |

`cmd_laser_on` for a laser that isn't enabled has **no effect**: the laser stays dark, just as a cut move only lights
enabled lasers. It is not refused, because the firmware checks the enable when the command runs, not when it arrives
(an enable sent just before it may still be waiting in the command buffer).

A laser lit by `cmd_laser_on` stays lit until `cmd_laser_off`, `cmd_laser_disable`, or a travel move. For example, a dot:

```
cmd_travel_abs_xy   x y        move to the dot, dark
cmd_laser_on        0
cmd_dwell           500        fire for 500 us
cmd_laser_off       0
```

A pierce at the end of a shape relies on rule 5 of "Moves and the Laser": the last cut leaves the laser lit, a `cmd_dwell`
holds it there, and `cmd_laser_off` ends it.

### Guide and Focus Lights
Many machines have low-power pointers in addition to their lasers. These are **not** lasers in the LBP sense:
they have no power or frequency, are never enabled with `cmd_laser_enable`, and are typically safe to use with the lid open.

| Command               | Arguments        | Arg Size |
|-----------------------|------------------|----------|
| `cmd_guide_light_on`  | uint8 laser index | 1        |
| `cmd_guide_light_off` | uint8 laser index | 1        |
| `cmd_focus_light_on`  | none             | 0        |
| `cmd_focus_light_off` | none             | 0        |

**Guide light:** an aiming beam that shows where a laser source's beam will land, such as a galvo's red dot
(which travels through the mirrors), or a gantry's pointer. On fiber sources it is often built into the source itself,
so the laser index selects *which source's* aiming beam.

If your machine has a single aiming beam shared by all sources (an external red diode, for example),
implement index `0` only, and reply to any other index with `cmd_nack` and `err_invalid_arg` (detail `0`).
LightBurn will then use index `0` regardless of which source is selected.

**Focus light:** a separate pointer (often two, angled to meet at the focal distance) used to set the focus height.
It is never steered, so it takes no arguments.

Firmware without one of these lights should reply to its commands with `cmd_nack` and `err_invalid_cmd`.

### Cut Type
This command is a work-in-progress, intended to give the firmware information about the upcoming cuts that might be helpful in motion planning.

| Command         | Arguments    | Arg Size       |
|-----------------|--------------|----------------|
| `cmd_cut_type`  | int16 value  | 2              |

Where value may be:
- `cut_type_normal`: a normal cut, no additional information encoded.
- `cut_type_scan_uni_x`: a unidirectional scan along the x axis.
- `cut_type_scan_uni_y`: a unidirectional scan along the y axis.
- `cut_type_scan_bi_x`: a bidirectional scan along the x axis.
- `cut_type_scan_bi_y`: a bidirectional scan along the y axis.

## Making a Cut
Generally, cuts or engravings will be programmed in the following pattern:
1. Settings for the cut, if they differ from those for the previous cut, are sent with respective commands - lasers are enabled or disabled, laser power and frequency are set, movement speed is set, etc.
2. If the laser is not already positioned at the start of the cut, a `cmd_travel_abs_xy` moves it there, dark.
3. `cmd_cut_abs_xy` commands perform the cut, firing the enabled laser(s).

## Raster Engraving
To aid in motion planning, LBP offers a special command for encoding raster lines.

| Command             | Arguments                                         | Arg Size     |
|---------------------|---------------------------------------------------|--------------|
| `cmd_raster_power`  | uint8 laser index, 0 <= N <= 15 uint16 power values| 1 + 2N       |

If the firmware receives this command, the next cut move (any `cmd_cut_abs_*` or `cmd_cut_rel_*`) should be assumed to be a raster line.
That cut move will engrave N "pixels" of equal length using the power settings received in the `cmd_raster_power` message.
The laser is to perform the movement at the set speed, changing output power as it moves to engrave all N pixel values in one pass.

## Jobs
We use the term "job" to refer to a series of programmed commands that encode a complete cutting/engraving task for the laser.
LBP uses commands with `_begin` and `_end` as bookend-style tags to indicate the context of these messages.

| Command                | Arg Size       | Description                                                     |
|------------------------|----------------|-----------------------------------------------------------------|
| `cmd_job_begin`        | 0              | Marks the start of job commands.                                |
| `cmd_job_header_begin` | 0              | Marks the start of commands in the job header.                  |
| `cmd_job_header_end`   | 0              | Marks the end of the job header.                                |
| `cmd_job_body_begin`   | 0              | Marks the start of commands that make up the action of the job. |
| `cmd_job_body_end`     | 0              | Marks the end of commands that make up the action of the job.   |
| `cmd_job_end`          | 0              | Marks the end of job commands.                                  |


Jobs are encoded with the following series of messages:
- `cmd_job_begin`
  - `cmd_job_header_begin`
    - *job setting message #1*
    - *job setting message #2*
    - ...
	- *final job setting message*
  - `cmd_job_header_end`
  - `cmd_job_body_begin`
    - *job command message #1*
    - *job command message #2*
	- ...
	- *final job command message*
  - `cmd_job_body_end`
- `cmd_job_end`

The `cmd_job_begin` and `cmd_job_end` bookends are important because they let the firmware know that a job is being executed.

**Note**
Currently, the Lightburn LBP implementation and the LBP simulator support only the following workflow for jobs:

1. LightBurn sends the entire job to the firmware as a **file**.
2. LightBurn sends the `cmd_execute` command to signal that the firmware should execute its received file.

### The Job Header

The Job header is a place to put settings that apply to the entire job.
So far, this consists of:

#### Job Cut Origin
In the context of a job or a framing operation, absolute moves in X and Y have the option to be sent relative to a specified origin.

| Command           | Arguments (code) | Arg Size       |
|-------------------|------------------|----------------|
| `cmd_cut_from`    | int8 code        | 1              |

This origin, represented as a single-byte argument, can be either:

- `cut_from_user_origin`: The User Origin, specified using configuration commands (see below).
- `cut_from_current_position`: The laser's XY position at the start of the job.
- `cut_from_absolute`: The laser's machine-specified `(0, 0)`.

`cmd_job_end` and `cmd_frame_end` signals the end of the `cmd_cut_from` context for a job or a frame respectively.

#### Job Bounds
LBP provides the following commands to inform the firmware of the boundaries of the job in absolute coordinates calculated from the previously-specified job origin.

| Command               | Arguments (μm)           | Arg Size       |
|-----------------------|--------------------------|----------------|
| `cmd_bounds_min_x`    | int32 minimum x position | 4              |
| `cmd_bounds_max_x`    | int32 maximum x position | 4              |
| `cmd_bounds_min_y`    | int32 minimum y position | 4              |
| `cmd_bounds_max_y`    | int32 maximum y position | 4              |
| `cmd_bounds_min_z`    | int32 minimum z position | 4              |
| `cmd_bounds_max_z`    | int32 maximum z position | 4              |
| `cmd_bounds_min_a`    | int32 minimum a position | 4              |
| `cmd_bounds_max_a`    | int32 maximum a position | 4              |
| `cmd_bounds_min_b`    | int32 minimum b position | 4              |
| `cmd_bounds_max_b`    | int32 maximum b position | 4              |
| `cmd_bounds_min_c`    | int32 minimum c position | 4              |
| `cmd_bounds_max_c`    | int32 maximum c position | 4              |
| `cmd_bounds_min_u`    | int32 minimum u position | 4              |
| `cmd_bounds_max_u`    | int32 maximum u position | 4              |
| `cmd_bounds_min_v`    | int32 minimum v position | 4              |
| `cmd_bounds_max_v`    | int32 maximum v position | 4              |

### The Job Body
This is where the action of the job is programmed. This will mostly consist of:
- commands for applying laser settings
- commands for applying cut settings
- commands for moving and cutting

### Files
A LBP **file** is a block of bytes transferred between LightBurn and the firmware. Every file has a **type**,
which says what its contents are:

| File Type              | Value  | Contents                                                        |
|------------------------|--------|-----------------------------------------------------------------|
| `file_type_job`        | `0x01` | A job: a list of LBP messages (see below). `cmd_execute` runs it. |
| `file_type_correction` | `0x02` | A galvo lens correction table: an `.lbpcor` file (see [Lens Correction Files](#lens-correction-files)). |

`0` is not a valid file type. Firmware that does not support a file type rejects it with `cmd_nack` and
`err_invalid_arg` (detail `0`, the file type argument).

A **job file** is simply a concatenated list of valid and complete LBP messages.
(Including the magic, Transaction ID, command, size, and checksum fields.)
Thus, the bytes in a job file can be parsed using the same algorithms as bytes coming in off the wire.
Messages in a job file always have Transaction ID `0`.

### Receiving a File
A **file** is sent with the following commands:

| Command          | Arguments                                     | Arg Size              |
|------------------|-----------------------------------------------|-----------------------|
| `cmd_file_begin` | uint8 file type, uint32 file size in bytes                    | 5                         |
| `cmd_file_chunk` | uint32 offset in bytes, then a slice of the file's contents   | 4 + (0 - `size_file_chunk`) |
| `cmd_file_end`   | uint32 CRC-32 of the whole file                               | 4                         |

1. **`cmd_file_begin`:** prepare storage for `size` bytes.
2. **`cmd_file_chunk`:** write the data at `offset`. If `offset` plus the data's length would end past `size`,
   refuse it with `err_transfer` (detail: `size`); this is the only check a chunk needs. Chunks may arrive in any order,
   and a repeated chunk simply rewrites the same bytes.
3. **`cmd_file_end`:** compute the CRC-32 (zlib / ISO-HDLC, the same as `lbp::crc32`; check value `0xCBF43926`) of the
   file's `size` bytes. If it doesn't match the argument, refuse with `err_invalid_file`. This one check catches missing,
   corrupted, and stray data, so the firmware never needs to track which chunks arrived.

LightBurn sends chunks in order, starting at offset `0`, each up to `size_file_chunk` bytes. Firmware that can only
append (for example, streaming to an SD card) may append in arrival order and ignore the offset: the CRC still catches
anything that went wrong. `lbp/checksum.h` provides `crc32` and an incremental `crc32_begin/update/end`.
Only one file transfer may be in progress at a time.

### TODO: More filesystem commands
More filesystem commands are planned but their designs are not finalized.
Possible functionalities include:
- Saving files to the machine
- Loading saved files
- Listing all files saved on the machine
- Deleting files saved on the machine

### Lens Correction Files
A galvo's lens and mirrors bend straight lines (bulge, skew, trapezoid) and stretch the field (scale).
The firmware removes that distortion using a **correction table**, uploaded by LightBurn as a file of type
`file_type_correction`. The table is an `.lbpcor` file. All multi-byte fields are big-endian.

| Part    | Contents                                                                              |
|---------|---------------------------------------------------------------------------------------|
| Header  | `header_size` bytes, described below.                                                 |
| Grid    | `grid_size * grid_size` cells, in the format `cell_format` names.                     |

The file has no checksum of its own; the transfer's `cmd_file_end` carries its CRC-32. Its length is exactly
`header_size + grid_size * grid_size * 8` bytes (for `cell_format` 1, the only format so far).

**Header** (version 1, 24 bytes):

| Offset | Field          | Type    | Value                                                                    |
|--------|----------------|---------|--------------------------------------------------------------------------|
| 0      | `magic`        | char[8] | ASCII `LBP_COR` followed by a null terminator (`lbpcor_magic`)           |
| 8      | `version`      | uint16  | `1` (`lbpcor_version`)                                                   |
| 10     | `header_size`  | uint16  | Size of the header in bytes; `24` for version 1                          |
| 12     | `field_size`   | int32   | Field span covered by the grid, edge to edge (μm). The field is square.  |
| 16     | `grid_size`    | uint16  | Nodes per side. Odd, and at least `3` (EZCAD3 uses `65`).                |
| 18     | `axis_flags`   | uint8   | The head's orientation (below). For LightBurn.                           |
| 19     | `composition`  | uint8   | The corrections the table holds (below). For LightBurn.                  |
| 20     | `cell_format`  | uint8   | `1` (`lbpcor_cell_int32_nm`): each cell is an int32 `dx` then an int32 `dy`, in nanometers. |
| 21     | reserved       | 3 bytes | Written as `0`, ignored on read.                                         |

A reader skips any header bytes past the fields it knows, using `header_size`, so later versions can add fields.

**Grid.** Cells are stored row by row, with x varying fastest; row 0 is the most negative y. With
`c = (grid_size - 1) / 2` (the centre node) and `step = field_size / (grid_size - 1)`, node (`col`, `row`) sits at
`x = (col - c) * step`, `y = (row - c) * step`. For a 65-node grid this is `(col - 32) * GridSize`.
Coordinates are field-centre coordinates, the same as `cut_from_absolute` positions on the wire (LightBurn has
already applied its axis swap and inversion).

**Applying the table.** Each cell stores the **correction** for a target at that node: the amount to subtract from the
target so the beam lands on it. To correct a target point `p`, the firmware interpolates the grid bilinearly at `p` and
**subtracts** the result: it commands `p - grid(p)`. These are not the raw measured distortion (where a commanded
point lands, minus the command): the two differ wherever the distortion varies across the field, and LightBurn works
out the correction when it builds the table. An all-zero table applies no correction. A point outside the field takes the correction of the nearest point on the field's edge: clamp each
coordinate of `p` to `±field_size / 2` for the lookup only (still subtract the result from the unclamped `p`), and
never extrapolate the grid. Cells are nanometers while positions are micrometers, and the interpolation multiplies cells by
fractional weights, so do this arithmetic in 64-bit integers or floating point.

An example reader and corrector, in integer arithmetic, is in [`examples/lbpcor.h`](../examples/lbpcor.h).

**Two dimensions only.** The table corrects the field at the working height it was measured at; on a lens that
isn't telecentric, the field's scale drifts slightly above or below that height. Heads that refocus across the field
(dynamic focus, usually without an f-theta lens) keep that focus calibration in the firmware: this table carries no Z.

**Axis flags.** The head's orientation when the table was made:

| Bit    | Name                    | Meaning                 |
|--------|-------------------------|-------------------------|
| `0x01` | `lbpcor_axis_swap`      | Galvo 2 drives X.       |
| `0x02` | `lbpcor_axis_invert_x`  | X polarity is reversed. |
| `0x04` | `lbpcor_axis_invert_y`  | Y polarity is reversed. |

**Composition.** Which corrections the table holds:

| Bit    | Name                    | Meaning                                                         |
|--------|-------------------------|-----------------------------------------------------------------|
| `0x01` | `lbpcor_has_scale`      | Field scale.                                                    |
| `0x02` | `lbpcor_has_rotation`   | Field rotation.                                                 |
| `0x04` | `lbpcor_has_offset`     | Field offset.                                                   |
| `0x08` | `lbpcor_has_skew`       | Skew (parallelism).                                             |
| `0x10` | `lbpcor_has_bulge`      | Bulge (pillow, barrel).                                         |
| `0x20` | `lbpcor_has_trapezoid`  | Trapezoid (keystone).                                           |
| `0x40` | `lbpcor_has_residual`   | Measured detail beyond these terms: the table can't be rebuilt from parameters. |

The firmware ignores `axis_flags` and `composition` and applies the table as written. They tell LightBurn how
the table was made. While the table is in use, LightBurn takes its axis swap and inversion from `axis_flags`
in place of the device's own settings, and uses identity (scale 1, rotation 0, offset 0) for each part of its own
field transform that `composition` says the table holds, so nothing is applied twice.

**Receiving the file.** At `cmd_file_end`, after the transfer's CRC-32 check, the firmware checks the file **on its own**:

| Problem                                                                    | Error                | Detail                     |
|----------------------------------------------------------------------------|----------------------|----------------------------|
| Unrecognized `magic`                                                       | `err_invalid_header` | `0`                        |
| Unsupported `version`                                                      | `err_invalid_header` | `8`                        |
| `header_size` less than `24`                                               | `err_invalid_header` | `10`                       |
| `field_size` not positive                                                  | `err_invalid_header` | `12`                       |
| `grid_size` even, less than `3`, or larger than this firmware can hold     | `err_invalid_header` | `16`                       |
| Unsupported `cell_format`                                                  | `err_invalid_header` | `20`                       |
| Length doesn't match the header                                            | `err_invalid_file`   | `0`                        |
| *(optional)* A cell's `dx` or `dy` is larger than half the field           | `err_invalid_file`   | `0`                        |

The last check is optional; it catches a table written in micrometers by mistake. A file that passes is **stored,
but not applied**: it replaces any previously stored table, and correction is off until it is applied with
`cmd_galvo_correction`.

**Lifetime.** LightBurn keeps the correction file and uploads it on every connection. Firmware may keep the
table across power cycles, but is not required to, and LightBurn never reads a table back.

#### Applying Correction

| Command                | Arguments                 | Arg Size |
|------------------------|---------------------------|----------|
| `cmd_galvo_correction` | uint8 enable (`0` or `1`) | 1        |

`cmd_galvo_correction` with `1` **applies** the stored table. If no valid table is stored it is refused with
`err_wrong_state` (detail: the state flags).

**The table's field replaces the configured one.** While a table is applied, the firmware uses the table's
`field_size` in place of `cfg_field_size`, both to map positions onto the mirrors and as the field's limits.
A correction table is made by measuring the lens, and its field is the measured one: a table for a
"100 mm" lens may say 78.82 mm. `cfg_field_size` keeps its stored value, and is used again once correction is off.
LightBurn shows the table's field as the workspace.

`cmd_galvo_correction` with `0` stops applying the table; the table stays stored, and the configured field is back
in use. LightBurn does this while its correction wizard marks a test pattern, so it measures the lens's raw
distortion, and applies the table again when the wizard closes.

Correction is **off** until applied, and goes back to off when a new table is received. Otherwise it keeps its last
state; in particular, a handshake does not change it (the handshake has no side effects), and neither does a change
to `cfg_field_size`. LightBurn uploads and applies the table on every connection, so a host that disconnects
mid-calibration leaves correction off only until it reconnects.

On connecting, LightBurn sends the configuration, uploads the table, then applies it. Firmware that keeps the table
across power cycles may also apply it at power-on, for operation without a host.

### Executing a Job
Lightburn will concatenate all the commands for a job into a **file** and send using the commands listed above.
Once a file has been sent, Lightburn can send `cmd_execute` to begin execution of the currently loaded file.

| Command        | Arg Size       | Description                                    |
|----------------|----------------|------------------------------------------------|
| `cmd_execute`  | 0              | Execute the file currently loaded as a job.    |
| `cmd_pause`    | 0              | Pause the job that is currently executing.     |
| `cmd_continue` | 0              | Continue a paused job.                         |
| `cmd_stop`     | 0              | Stop all movement, turn off every laser, and cancel any job and all queued actions. |

`cmd_stop` is a safety command. The firmware must act on it **immediately**, ahead of anything in its command buffer,
and must never refuse it:

- **All movement stops**, including jogs and homing.
- **Every laser is turned off**, whether it was lit by a cut move or by `cmd_laser_on`.
  This is the one place a laser goes dark without a move or `cmd_laser_off`. Guide lights are not affected.
- **Any job or frame ends**, and the command buffer is discarded. For a job that was running, its `event_result` reports `err_canceled`.

`cmd_stop` does not clear a fault.

### Faults
A **fault** is anything that makes it unsafe to keep operating: an e-stop, a hard limit, an open interlock (on firmware that
treats it as a fault), a source or driver error.

| Command           | Arg Size | Description                                  |
|-------------------|----------|----------------------------------------------|
| `cmd_clear_fault` | 0        | Acknowledge and clear a latched fault.       |

1. **When a fault happens, the firmware acts as if it had received `cmd_stop`:** all movement stops, every laser is turned off,
   any job or frame ends, and the command buffer is discarded. A running job's `event_result` reports `err_fault`.
   It sets `state_fault` and sends `event_fault` with the reason.
2. **Faults latch.** `state_fault` stays set until the fault is cleared, even if the cause goes away (a limit switch is
   released, an e-stop is reset). This makes the operator acknowledge it. A fault can be cleared by `cmd_clear_fault`, or by
   a deliberate reset on the machine itself, such as a reset button, if the firmware has one. A power cycle also clears it.
   A local reset follows the same rules as `cmd_clear_fault` (rule 4); LightBurn sees `state_fault` clear in the next state query.
   LightBurn sends `cmd_clear_fault` when it connects.
3. **While `state_fault` is set,** commands that would start motion or fire a laser are refused with `err_fault`.
   Queries, configuration, file transfers, `cmd_stop`, and `cmd_clear_fault` are still accepted.
4. **`cmd_clear_fault`:**
   - If the cause is still present (the e-stop is still pressed, the interlock is still open), it is refused with `err_fault`,
     and the fault stays latched.
   - Otherwise the firmware clears `state_fault` and responds. The machine is idle: nothing resumes, and no laser turns on.
     A loaded file stays loaded.
   - With no fault latched, it does nothing and responds, so a retry is always safe.
5. **Position.** If the fault may have cost the machine its position (a hard limit, or stopping abruptly mid-move),
   the firmware also sets `state_needs_home`. Clearing the fault does not clear it; homing does.

**Conditions that aren't faults.** An open door (`state_door_open`) only reflects the door right now; it does not latch and
needs no clearing. Firmware decides which of its conditions are faults; those that are must follow the rules above.

One advantage of sending a job as a file is that a job can be sent once and then executed multiple times, enabling workflows
such as manual moving of the material or changing the **user origin** between executions.

### TODO: Streaming vs. Files
We intend to implement commands to allow LightBurn to ask the firmware what method of job delivery is preferred:
command streaming or bulk delivery (in a file). These commands and workflows have not yet been designed.

## Framing
**Framing** is a useful operation that Lightburn provides as a sanity check for its users.
The laser is moved in such a way as to demonstrate the bounds of the cutting job.
It can do this either as a simple bounding rectangle or a tight outline.

There are no frame-specific movement commands, but LBP does provide bookend commands to let the firmware know that
the contained movement commands are part of a framing operation.

| Command            | Arg Size       | Description                                                                     |
|--------------------|----------------|---------------------------------------------------------------------------------|
| `cmd_frame_begin`  | 0              | Indicates that all following movement commands are part of a framing operation. |
| `cmd_frame_end`    | 0              | Marks the end of a framing operation.                                           |

A frame uses the ordinary movement and light commands, and the ordinary rules for which moves fire.
A frame traced with the guide light (a galvo, or a gantry with a pointer) uses **travel** moves, so the laser never fires,
and switches the guide light with `cmd_guide_light_on/off`. A gantry that frames with the laser at low power uses
**cut** moves, with the cut speed set to the frame speed.

As within jobs, `cmd_cut_from` may be included (probably just after `cmd_frame_begin`) to inform the firmware on how to interpret absolute moves.

### Example: Guide Light Frame
Two shapes, framed with the guide light, with the guide light blanked while moving between them:

```
cmd_frame_begin
cmd_cut_from			   cut_from_user_origin
cmd_travel_speed_xy        frame speed
cmd_galvo_laser_on_delay   0 0        (galvo: all galvo delays are zeroed while framing; laser 0, 0 us)
cmd_galvo_laser_off_delay  0 0
cmd_galvo_polygon_delay    0
cmd_galvo_end_delay        0
cmd_galvo_travel_delay     0 0 0
cmd_guide_light_on         0
cmd_travel_abs_xy  ...                outline of the first shape, guide light on
cmd_guide_light_off        0          blank before moving to the next shape
cmd_travel_abs_xy                     to the second shape
cmd_dwell                  settle time (us), so the light comes on where the mirrors have stopped
cmd_guide_light_on         0
cmd_travel_abs_xy  ...                outline of the second shape, guide light on
cmd_guide_light_off        0
cmd_frame_end
```

The laser on/off delays apply only to lasers lit by cut moves, never to guide lights, so the firmware toggles the guide light
exactly where it appears in the sequence. Framing zeroes all galvo delays; the explicit `cmd_dwell` lets the mirrors
settle before the guide light comes back on. (The example zeroes laser 0's on and off delays only: a frame fires no
laser, so they don't affect it.)

## Galvo Delays
A galvo's mirrors lag behind the commanded position: they take time to speed up, trail behind while moving, and
ring when they stop. The laser switches almost instantly. These delays line the laser up with where the mirrors
really are. They are the same settings galvo controllers such as EZCAD and BSL use.

| Command                     | Arguments                         | Applies                                                              | Also known as        |
|-----------------------------|-----------------------------------|----------------------------------------------------------------------|----------------------|
| `cmd_galvo_laser_on_delay`  | uint8 laser index, int32 μs (may be negative) | When a cut move lights that dark laser: it fires this long after the move starts (negative: before it starts) | Laser On TC          |
| `cmd_galvo_laser_off_delay` | uint8 laser index, int32 μs       | When that laser, lit by a cut move, goes dark (a travel move or `cmd_laser_off`): it stays lit this long after that cut move ends | Laser Off TC         |
| `cmd_galvo_polygon_delay`   | int32 μs                          | At each vertex between two consecutive cut moves, scaled by the turn angle. | Polygon TC           |
| `cmd_galvo_end_delay`       | int32 μs                          | After the last cut move before the lasers go dark: wait this long, measured from the end of that cut move, before continuing | End TC, mark delay   |
| `cmd_galvo_travel_delay`    | int32 min μs, int32 max μs, int32 dist μm | Min and max delays after travel move of length d. Max if d ≥ dist, else scaled by d. | Jump delay           |

- **Per layer.** LightBurn sends all five with each layer's settings. Each stays in effect until it is changed.
- **Per laser: on and off only.** Each laser switches with its own latency, so it has its own on and off delays,
  named by its laser index (sent for each laser the layer uses). A laser index the machine doesn't have is refused with
  `err_invalid_arg`; a disabled laser keeps its delays for when it is enabled. The polygon, end and travel delays time
  the mirrors, which all lasers share, so they have no laser index.
- **Defaults.** Until a job sets them, the firmware uses its `cfg_galvo_*` defaults. The on and off defaults apply to
  every laser.
- **Dwells are exact.** `cmd_dwell` never has a galvo delay added: it waits exactly as long as it says.
- **Firing in place is never delayed.** `cmd_laser_on` and `cmd_laser_off` with no cut move between them switch the laser
  exactly where they appear, like a dwell.
- **Guide lights are never delayed.** The laser on/off delays apply only to lasers.


## Queries
The responses to all commands discussed above have been quite simple - an acknowledgment consisting of the same command code and no arguments.
We now introduce commands with non-trivial responses. These query commands do not have arguments, but their responses do.

Let's start with the most straightforward queries: what is the current laser position?

### Current Position
The following queries are received from LightBurn with no arguments. Much like movement commands,
any commands composed of `query_pos` (the high byte) and a bitwise combination of `axis_*` values
constitutes a valid position query, and responses values should be sent as `int32` values in the following order,
for each axis present:
`x`, `y`, `z`, `a`, `b`, `c`, `u`, `v`.

| Command (Query)  | Response Arguments (positions in axis units  | Arg Size       |
|------------------|----------------------------------------------|----------------|
| `cmd_pos_x`      | int32 X                                      | 4              |
| `cmd_pos_y`      | int32 Y                                      | 4              |
| `cmd_pos_z`      | int32 Z                                      | 4              |
| `cmd_pos_a`      | int32 A                                      | 4              |
| `cmd_pos_b`      | int32 B                                      | 4              |
| `cmd_pos_c`      | int32 C                                      | 4              |
| `cmd_pos_u`      | int32 U                                      | 4              |
| `cmd_pos_v`      | int32 V                                      | 4              |
| `cmd_pos_xy`     | int32 X, int32 Y                             | 8              |
| `cmd_pos_xyz`    | int32 X, int32 Y, int32 Z                    | 12             |
| `cmd_pos_abc`    | int32 A, int32 B, int32 C                    | 12             |
| `cmd_pos_xyza`   | int32 X, int32 Y, int32 Z, int32 A           | 16             |
| `cmd_pos_xyzu`   | int32 X, int32 Y, int32 Z, int32 U           | 16             |
| `cmd_pos_xyzabc` | int32 X, int32 Y, int32 Z, int32 A, int32 B, int32 C | 24             |

These positions are expected to be reported in machine coordinates, relative to absolute machine zero.

### Machine State
"State" can mean a lot of things, but in the case of the query `cmd_get_state`, it refers to a set of flags which broadly describes what the machine is
doing at the time of the query.

| Command (Query)  | Response Arguments    | Arg Size       |
|------------------|-----------------------|----------------|
| `cmd_get_state`  | int32 state flags     | 4              |

The response argument is a bitwise-OR composition of zero or more of the following flags:
- `state_moving`: The machine is moving, either from operator or programmed commands.
- `state_executing_job`: The machine is executing a job.
- `state_executing_frame`: The machine is executing framing commands.
- `state_paused`: The machine is paused mid-job.
- `state_receiving`: The machine is currently receiving a file from LightBurn.
- `state_file_loaded`: A file is loaded and ready to execute.
- `state_computing`: The machine is performing a non-trivial calculation.
- `state_fault`: A fault prevents operation (e.g. an open interlock, e-stop, or hardware fault). Latched: it stays set until the fault is cleared (by `cmd_clear_fault`, a reset on the machine, or a power cycle), even if the cause has gone. While it is set, the firmware refuses commands that would start motion or fire a laser, with `cmd_nack` and `err_fault`. See [Faults](#faults).
- `state_pedal_down`: The foot pedal (start input) is currently pressed. Presses themselves are reported by `event_input`.
- `state_door_open`: The enclosure door or lid is open.
- `state_interlock_open`: The safety interlock circuit is open, so the laser cannot fire. A firmware that treats this as a fault also sets `state_fault`.
- `state_needs_home`: The machine's position can't be trusted: it hasn't homed since power-up, or a fault may have cost it its position. Cleared by homing. LightBurn offers to home before running a job. Machines without homing (including galvos) never set it.

Many simultaneous flags are possible - for example it is quite reasonable to be moving during a job.

**Idle.** There is no idle flag. The machine is idle when none of the activity flags is set: `state_moving`,
`state_executing_job`, `state_executing_frame`, `state_paused`, `state_receiving` and `state_computing`
(`state_activity_mask` in `spec.h`). Paused counts as activity, since a job is still in progress. The other flags
describe the machine's condition and can be set while it is idle: a machine with its door open, a file loaded or a
fault latched is still idle. Test for idle with `(state & state_activity_mask) == 0`, never `state == 0`.

**Note:** More state flags may prove necessary as development continues.

### Command Buffer
The firmware holds programmed commands in a command buffer and executes them in order. When LightBurn streams
commands (for example while framing), it uses these queries to send no more than the buffer has room for, instead of
filling it and being refused with `err_buffer_full`.

| Command (Query)       | Response Arguments                      | Arg Size |
|-----------------------|-----------------------------------------|----------|
| `cmd_buffer_capacity` | uint32 total command slots              | 4        |
| `cmd_buffer_free`     | uint32 command slots free right now     | 4        |

- **The unit is one buffered command.** Every command that goes into the buffer takes one slot, whatever its size:
  moves, settings, dwells, and laser and light switching. Queries and immediate commands (`cmd_stop`, `cmd_pause`,
  `cmd_continue`, jog start and stop) never take a slot and are never refused with `err_buffer_full`.
- **`cmd_buffer_capacity` is fixed** for the firmware. LightBurn reads it once after the handshake.
- **`cmd_buffer_free` is a guarantee:** if it reports *n*, the next *n* buffered commands will not be refused with
  `err_buffer_full`. Commands executed meanwhile may free more.
- Firmware that doesn't provide these queries answers them with `cmd_nack` and `err_invalid_cmd`. LightBurn then
  paces streamed commands by time instead.

## Configuration
The machine's configuration represent characteristics or settings of the machine that are expected to persist between power settings.
These may include default behaviors such as movement speeds, more granular characteristics such as acceleration values, or physical properties such as rotary dimensions.
Configuration commands can either represent **get** or **set** operations, depending on whether the message includes arguments.

Configuration commands can be easily identified because their symbol names begin with the `cfg_`.

**Note:** The current set of configuration codes represents an early best-guess and is subject to heavy change as development progresses.

### Configuration Query (Get)
Configuration Query (Get) messages use the Configuration code as their command code and have no arguments.
The firmware is to respond to these messages with the same code and a 4-byte argument.
Most of the time this is just a 32-bit integer, but flags are also possible.

As an example, the firmware may receive a message containing `cfg_x_home_offset` and no arguments.
This indicates a query for that configured value.

| Command (Query)     | Response Arguments | Arg Size       |
|---------------------|--------------------|----------------|
| `cfg_x_home_offset` | int32 X (μm)       | 4              |

The firmware responds with the `int32` X homing offset in micrometers.

### Configuration Assignment (Set)

**Setting** a configuration value actually requires two commands.
LightBurn will send a message with the configuration code and a 32-bit argument.
The firmware acknowledges this request with the same command and no arguments.
LightBurn may then send many more configuration set messages. These are all responded to in turn.

The firmware does not **latch** these new values, however, until it receives a message with the command code
`cmd_commit_cfg`. Upon receipt of this message, all previous configuration set commands are completed.

**Note**: Configuration queries return the last value for that configuration code that **has been committed**.
