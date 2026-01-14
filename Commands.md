# Commands

## Join Command

Joins a player to a build competition. Initiates the join process, assigns a plot, and teleports the player to the competition server after confirmation.

### Syntax

```
/compadmin join <serverId|compId> [playerName]
```

### Parameters

- `serverId|compId` - Server ID (string) or competition ID (integer). Required.
- `playerName` - Target player name. Optional. Requires `comp.join.others` permission.

### Permissions

| Permission | Default | Description |
|------------|---------|-------------|
| `comp.join` | `false` | Join competitions as self |
| `comp.join.others` | `OP` | Join other players to competitions |

### Examples

```bash
# Player joins themselves
/compadmin join comp1

# Player joins using competition ID
/compadmin join 42

# Admin joins another player
/compadmin join comp1 PlayerName
```

### Behaviour

1. Validates competition state (must be Open)
2. Checks whitelist status
3. Verifies competition capacity
4. Displays competition information (theme, prizes, criteria, end date)
5. Creates confirmation requiring `/agree <theme>`
6. Assigns plot and teleports on confirmation

> [!NOTE]
> Players must be online to join. The join process requires confirmation via `/agree <theme>` within 20 seconds.

> [!WARNING]
> If a player already has a pending confirmation, the join attempt is silently ignored.

### Error Messages

- `join.denied.not-running` - Competition not open or server offline
- `join.denied.full` - Competition at capacity
- `join.denied.whitelist` - Player not whitelisted
- `join.denied.timeout` - Confirmation expired
- `join.denied.token` - Incorrect theme confirmation

---

## View Command

Teleports a player to a competition server for viewing without joining. Alias: `visit`.

### Syntax

```
/compadmin view <serverId|compId> [playerName]
/compadmin visit <serverId|compId> [playerName]
```

### Parameters

- `serverId|compId` - Server ID (string) or competition ID (integer). Required.
- `playerName` - Target player name. Optional. Requires `comp.view.others` permission.

### Permissions

| Permission | Default | Description |
|------------|---------|-------------|
| `comp.view` | `false` | View competitions as self |
| `comp.view.others` | `OP` | Send other players to view competitions |

### Examples

```bash
# Player views competition
/compadmin view comp1

# Using alias
/compadmin visit comp1

# Using competition ID
/compadmin view 42

# Admin sends another player
/compadmin view comp1 PlayerName
```

### Behaviour

1. Validates server and competition exist
2. Checks competition state (must not be Closed)
3. Teleports player to competition server via BungeeCord

> [!NOTE]
> Players must be online to view. Viewing does not require confirmation or plot assignment.

### Error Messages

- `visit.denied.closed` - Competition closed or server offline
- `info.unknown-server` - Server or competition not found
- `info.none` - No competition assigned to server

---

## Competition Identification

Both commands accept either:
- **Server ID**: String identifier (e.g., `comp1`, `build-server-2`)
- **Competition ID**: Integer from database (e.g., `42`, `100`)

The command attempts server ID lookup first, then falls back to competition ID if the identifier is numeric.
