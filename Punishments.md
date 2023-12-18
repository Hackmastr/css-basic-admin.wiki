# Getting started

## Features

### 1. Muting 🔇

```bash
/mute <target> [duration] [reason]
```
- `<target>`: this can be an in-game target or a steamID.
- `<duration>`: (optional) Duration in minutes.
- `<reason>`: (optional) Reason.

### 2. Gagging 💬
```bash
/gag <target> [duration] [reason]
```
- `<target>`: this can be an in-game target or a steamID.
- `<duration>`: (optional) Duration in minutes.
- `<reason>`: (optional) Reason.

### 3. Banning ⛔
```bash
/ban <player> [duration] [reason]
```
- `<target>`: this can be an in-game target or a steamID.
- `<duration>`: (optional) Duration in minutes.
- `<reason>`: (optional) Reason.

> [!NOTE]
> Optional fields have configurable values.


## Configuration

### Database

> [!CAUTION]
> In order for bans/mutes/gags to expire, MySQL/MariaDB events scheduler must be *on*.

You can check if it's `ON`:
   ```sql
   SHOW VARIABLES LIKE 'event_scheduler';
   ```

If the result is `OFF`, then it must be enabled. 
More info at: 
- [Mysql docs.](https://dev.mysql.com/doc/refman/8.0/en/events-configuration.html)
- [MariaDB docs.](https://mariadb.com/docs/server/ref/mdb/system-variables/event_scheduler/)

### Config.

```json
{
  "database": {
    "host": "192.168.0.118",
    "username": "root",
    "password": "12345",
    "database": "basic_admin",
    "tablePrefix": "ba",
    "port": 3306,
    "serverId": -1
  },
  "punishments": {
    "defaults": {
      "ban_duration": 30,
      "gag_duration": 30,
      "mute_duration": 30
    }
  },
  "ConfigVersion": 1
}
```

#### Database config
|Field|Default|About|
|---|---|---|
|`tablePrefix`|`ba_`|Tables prefix. Can be left empty.|
|`serverId`|-1|Reserved.|


#### Punishments default values
|Field|Default|About|
|---|---|---|
|`ban_duration`|30|Default ban duration, if none is provided with the command.|
|`gag_duration`|30|Default gag duration, if none is provided with the command.|
|`mute_duration`|30|Default mute duration, if none is provided with the command.|


