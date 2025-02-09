# Triggers module docs

## Structure
Every trigger is a json object like this one:
`{'m': 'test', 'id': 123, 'action': {'type': 'callback', 'data': {'callback_id': 'test'}}, 'delay': 1, 'filters': {'is_admin': False, 'contains': True, 'ignorecase': True, 'from_users': [], 'chats': []}}`

It must contains 'm' - it's a text on which module will trigger
'id' field automatically generates
'action' - what will module do?
'delay': delay before running trigger (in seconds) (default: 0)
'filters' - just filters. If at least one fails to execute, the trigger won't run.

## Actions
there are four action types:

* "answer" - most primitive action type. Module will reply to message sender with text in data["text"] field
* "invoke" - will execute any commands in userbot. Trigger must contain "command" field in action.data. "args" can be given in the field of the same name
* "delete" - will delete sender's message
* "callback" - executes python code. Trigger must contain "callback_id" field in action.data. What is callback_id? It's just a string that you specify when create callback. You can create callback using ".tcallback [callback_id: str] <reply to python code>" command.