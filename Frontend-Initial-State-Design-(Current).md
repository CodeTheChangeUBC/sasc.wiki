```json
{
    "chat": {
        "connected": "whether a user is connected to the chat or not"
    },
    "auth": {
        "error": "error message",
        "role": "counsellor, user, or null if not authenticated",
        "success": "success message"
    },
    "counsellor": {
        "counsellor": "counsellor object",
        "students": "list of students",
        "error": "error message",
        "success": "success message"
    },
    "user": {
        "user": "user object",
        "error": "error message",
        "success": "success message"
    },
    "rooms": [{
        "title": "The name of the group chat (Do we need this?)",
        "humans": "the user/counsellor pair in this chat",
        "messages": "A list of message objects"
    }],
    "activeRoom": "id of the active room",
    "smssettings": {
        "sms": "sms settings object",
        "error": "errors pertainng to sms settings",
        "success": "success message"
    }
}
```