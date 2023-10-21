# Using the CLI in Smoelenboek-Backend
Smoelenboek-backend is not just a typical backend project; it comes with a built-in CLI functionality. This guide provides insights into how the CLI operates and instructions for creating new CLI commands.

## Creating CLI Commands
[Yargs](https://yargs.js.org/docs/) is a powerful tool for building Node.js command-line applications. Smoelenboek-backend uses Yargs to structure its CLI commands.

To create a new command:
1. Navigate to the `src/Commands` directory.
2. Create a new file for your command, e.g., `HelloWorldCommand.ts`
3. Structure your command in the following style:

```js
exports.command = 'get <source> [proxy]'

exports.describe = 'make a get HTTP request'

exports.builder = {
  banana: {
    default: 'cool'
  },
  batman: {
    default: 'sad'
  }
}

exports.handler = function (argv) {
  // do something with argv.
}
```

The command simply needs to export:
* `exports.command`: string (or array of strings) that executes this command when given on the command line, first string may contain positional args
* `exports.aliases`: array of strings (or a single string) representing aliases of `exports.command`, positional args defined in an alias are ignored
* `exports.describe`: string used as the description for the command in help text, use `false` for a hidden command
* `exports.builder`: object declaring the options the command accepts, or a function accepting and returning a yargs instance
* `exports.handler`: a function which will be passed the parsed argv.
* `exports.deprecated`: a boolean (or string) to show deprecation notice.

## Executing
After you've created your command, you can execute it using the following:
``` yarn workspace smoelenboek-backend run execute <command> ```