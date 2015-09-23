# HTTP REST API Documentation

## URL Scheme

`/groups/<group-name>/channels/<channel-name>/`

## Methods

* GET `/groups/` - Returns a list of available/accessible groups
* GET `/groups/<group-name>/` - Returns information about a group, including the channels available in the group
* GET `/groups/<group-name>/channels/` - Returns a list of channels in a group
* GET `/groups/<group-name/channels/<channel-name>/` - Returns info about a specific channel

* POST `<group object JSON message>` to `/groups/` - Create a new group
 * HTTP 201 - Message accepted, group will be created
 * HTTP 400 - Invalid request, something wrong with your group structure
 * HTTP 403 - Permission denied, you are not allowed to make new groups
 * HTTP 501 - Not implemented, this server has a fixed set of available groups

* POST `<channel object JSON message>` to `/groups/<group-name>/channels/` - Create a new channel
 * HTTP 201 - Message accepted, channel will be created
 * HTTP 400 - Invalid request, something wrong with your channel structure
 * HTTP 403 - Permission denied, you are not allowed to make new channels
 * HTTP 501 - Not implemented, this server has a fixed set of available channels

* POST `<taxii message(s)>` to `/groups/<group-name>/channels/<channel-name>/` - Add TAXII message(s) to the channel
 * HTTP 202 - Message(s) accepted, message will be transmitted to the channel
 * HTTP 400 - Invalid request, something wrong with your message structure
 * HTTP 403 - Permission denied, you can not post to this channel
 * HTTP 501 - Not implemented (This is a read only channel)

* GET `/groups/<group-name>/channels/<channel-name>/[?param1=val1...]` - Get TAXII messages from a channel with an optional filter
 * HTTP 200 - Response fulfilled
 * HTTP 204 - No new data
 * HTTP 400 - Invalid request
 * HTTP 403 - Permission denied
 * HTTP 501 - Not implemented (This is a write-only channel)

**Open Questions:**

1. If we permit POSTing multiple messages, how are different message dispositions handled? (e.g., message 1 was accepted, message 2 was re-written, and message 3 was rejected)
2. How is content negotiated? At the channel level, at the message level? Something else?
 1. MSD Opinion: Should try to leverage HTTP Content-Types/MIME Types
3. Should there be update and destroy (PUT and DELETE)? Renaming channels could be complicated and have weird side effects given the name is in the URL, but changing permissions for existing channels might be a requirement.
4. We should think about long polling vs. other options
 1. https://developer.mozilla.org/en-US/docs/Web/API/EventSource
5. Should the REST API include mechanisms for modifying permissions, or should that be an implementation-specific thing?
6. Groups. Does the current design work?

## Control Messages

### Group Create Object
```python
{
 "name": "<group-name>",
 "description": "[group-description]", # Optional user-friendly description of what this group contains
 "permissions": {}, # Some type of TBD structure to denote who can see channels in this group
 "channels": [CHANNEL objects] # Not present in POST - present in GET, returns channels that exist in this group
 # Other fields?
}
```

**Open questions:**

1. Should it be possible to specify a list of channel_create messages in a group_create message?


### Channel Create Object
```python
{
 "name": "<channel-name>",
 "description": "<channel-description>", # Optional user-friendly description of what is on the channel
 "permitted_messages": ['msg1', 'msg2'],  # Empty list denotes ALL messages are permitted (?)
 "content_type": "<content type>" # Content type of the channel (MIME types? text/x-stix, text/x-openioc? ),
 "ttl":<TTL_in_ms> # TTL of any content in this channel before it is purged from your view. IE, how often you must poll to guarantee to not miss any messages.
}
```

**Open questions:**

1. Should permissions be somehow provided/optional in the message?