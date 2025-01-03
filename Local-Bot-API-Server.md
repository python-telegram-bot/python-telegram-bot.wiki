Since Bot API 5.0, Telegram made the [Bot API server](https://github.com/tdlib/telegram-bot-api) open source, allowing you to host your own instance. For details on what benefits hosting your own instance has and how it works, please see the [official docs](https://core.telegram.org/bots/api#using-a-local-bot-api-server).

Bot API 5.0 (and therefore local API server) is supported by PTB since v13.1.

## How to use a local Bot API Server with PTB

* Before you can move your bot from the official server cloud to a self hosted server, you need to call the [`log_out`](https://python-telegram-bot.readthedocs.io/telegram.bot.html#telegram.Bot.log_out) method.
* Before moving from one self hosted instance to another, you need to use the [`delete_webhook`](https://python-telegram-bot.readthedocs.io/telegram.bot.html#telegram.Bot.delete_webhook) and [`close`](https://python-telegram-bot.readthedocs.io/telegram.bot.html#telegram.Bot.close) methods.
* To make PTB aware that you're not using the official server, pass the following to your [`ApplicationBuilder`](https://python-telegram-bot.readthedocs.io/en/latest/telegram.ext.applicationbuilder.html#telegram.ext.ApplicationBuilder.base_url) (or [`Bot`](https://python-telegram-bot.readthedocs.io/en/latest/telegram.bot.html#telegram.Bot.params.base_url)):
  * `base_url='your-bot-api-server.com/bot'`

### Working with files
* When running the server with the `--local` flag
  * you need to set `local_mode=True`
  * `get_file` will give you the local file path as `file_path`. PTB detects that, so that `await get_file(…).download_to_drive()` just returns the local file string instead of downloading it.
  * you can send files by passing `'file:///absolute/path/to/file'` instead of an URL or a file handle.
  * passing relative paths (without prefix) or even passing `pathlib.Path` objects is supported as well, even if you're not running in `local` mode, in which case it will be opened and send via upload as usual.
  * To adjust for larger file sizes transmitted between PTB and the local API server, it may be beneficial to extend the timeout values for networking operations. See the wiki pages on [[handling networking errors|Handling-network-errors]] as well as on [[adding defaults|Adding-defaults-to-your-bot]]. Additionally, it may be beneficial to not read the complete file into memory before sending it, but rather stream it. This can be achieved by setting the parameter [`read_file_handle`](https://docs.python-telegram-bot.org/en/stable/telegram.inputfile.html#telegram.InputFile.params.read_file_handle) to `False`. See also [[this wiki page|Working-with-Files-and-Media]].
* When running the server *without* the `--local` flag
  * you need to set `base_file_url='your-bot-api-server.com/file/bot'`
  * the Bot API server does *not* automatically serve the files obtained by `get_file()`, see [telegram-bot-api/#26](https://github.com/tdlib/telegram-bot-api/issues/26). So be aware that you have to run a web server which serves them, otherwise you will run into 404 errors.