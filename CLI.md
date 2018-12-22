# Included Commands

## `php pillar server`
_This will boot a standard PHP internal server._

Define the host and port used in your `.env` file using the following parameters:
```
HOST=
PORT=
```

If these are empty they will default to `localhost` and `8080` respectively.

---

## `php pillar exportpatterns`
_This command will take your patterns and copy them to your desired destination._

Define **absolute** source and destination paths in your `.env` file using the following parameters:
```
# Patterns
EXPORT_PATTERNS_SRC=
EXPORT_PATTERNS_DEST=
```

**Patterns** are copied from A to B with filtering.  
This will maintain the directory structure but only export your `.twig` files.

The EXPORT_PATTERNS_SRC should be an absolute path to your pillar projects library directory:
(eg. /mnt/e/Work/Projects/m/my-pillar-project/library/.)

The EXPORT_PATTERNS_DEST should be an absolute path to a destination of your choice:
(eg. /mnt/e/Work/Projects/m/my-wordpress-timber-project/web/app/themes/my-theme/views/)

---

## `php pillar exportdirectory`
_This command will take a directory and copy it complete to your desired destination._

Note: I use this command to copy compiled assets from my pattern library (Pillar) to a destination (Commonly a Wordpress theme directory).

Define **absolute** source and destination paths in your `.env` file using the following parameters:
```
# Patterns
EXPORT_DIRECTORY_SRC=
EXPORT_DIRECTORY_DEST=
```

The `EXPORT_DIRECTORY_SRC` should be an absolute path to your compiled assets directory:  
(eg. `/mnt/e/Work/Projects/m/my-pillar-project/assets/`.)

The `EXPORT_DIRECTORY_DEST` should be an absolute path to a destination of your choice:  
(eg. `/mnt/e/Work/Projects/m/my-wordpress-timber-project/web/app/themes/my-theme/assets/`)

---

## `php pillar exporthtml`
_This command will take your library pages, compile and save as HTML._

Define an **absolute** destination path in your `.env` file using the following parameters:
```
# Patterns
EXPORT_HTML_DEST=
```
Note: This command also uses the `EXPORT_PATTERNS_SRC` to source library patterns.

---

# Add your own commands

Quick start steps:
1. Duplicate `./commands/ExampleCommand.php` and name it `MyCommand.php`
2. Change the class name in `MyCommand.php` from `ExampleCommand` to `MyCommand`.
3. Amend the `setName` and `setDescription` methods to suit your command. (`mycommand` and `my commands description`).
4. The actual command script belongs inside the `execute` method. By default all the `example` command does is echo `Example Command Executed` to your console.
5. Amend the `./commands.php` bootstrap file to include the new command using the included example as a guide. 
6. Run `php pillar mycommand` to execute.