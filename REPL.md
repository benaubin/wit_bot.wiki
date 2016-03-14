To start a REPL, type

    $ wit
You need either the `WIT_ACCESS_TOKEN` environmental variable set or to specify a token (`-t TOKEN`). 

wit_bot will then load into a REPL:

    $ wit
    Starting Wit REPL:
    wit> 

You can type something, and wit_bot will respond with what it understands (with color):

    $ wit
    Starting Wit REPL:
    wit> This is a cool test.

[Click to see the entire output - it's somewhat long ![Output](http://i.imgur.com/5xSHGYT.png)](https://github.com/penne12/wit_bot/wiki/REPL-Output)

If it's more your style, you can get a JSON output.

```
$ wit -j
Starting Wit REPL:
wit:> This is a cool test.
```

```json
{
  "_text": "This is a cool test.",
  "confidence": 0.571,
  "intent": "Test",
  "entities": {
    "word": [
      {
        "type": "value",
        "value": "This"
      }
    ],
    "adjective": [
      {
        "type": "value",
        "value": "cool"
      }
    ],
    "thing": [
      {
        "type": "value",
        "value": "test"
      }
    ]
  }
}
```

You can also read have wit_bot read from stdin:

    $ echo "This is a cool test." | wit -i -j
    {"_text":"This is a cool test.","confidence":0.571,"intent":"Test","entities":{"word":[{"type":"value","value":"This"}],"adjective":[{"type":"value","value":"cool"}],"thing":[{"type":"value","value":"test"}]}}


It will take each line, process it, and return a JSON object until <kbd>CMD</kbd><kbd>D</kbd> is pressed (EOD is sent).


While using the REPL, you can access the last message by typing `!`. You can access the outcome by typing `!!`. Anything after the exclamation point is evaluated as code:

```
wit > !
  > message
...
wit > !!
  > message.outcome
...
wit > !!intent
  > message.outcome.intent
...
```

For more information on usage, type

```bash
$ wit --help
```