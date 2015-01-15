## Listening for events.

There is two ways to listen for events. If you're creating a plugin it is VERY important you use the following code:

```php
$this->listenForEvent('event', $function, $priority = 5);
```

If you don't use `listenForEvent`, the event will **continue to listen even after the plugin is unloaded.** This is a PHP limitation.


If you are extending/modifying Dan's core, the following function will work anywhere:

```php
Event::listen('event', $function, $priority = 5);
```
It will return an `Event` object.

`$priority` is optional. Default is `5`.


## Events 
The following events are available from the core.

### irc.packet.ping
Triggers on a PING packet.

**BE AWARE:** Relying on this to do time-specific jobs is not a good idea. Each IRC server has a different ping rate, and can vary between a few seconds to a few minutes.

**Example:**

```php
Event::listen('irc.packet.ping', function(EventArgs $event) {
    //handle a cron-like job.
});
```

**Event Args:**
None.


***

### irc.packet.privmsg
Triggers on a PRIVMSG packet.

**Example:**

```php
Event::listen('irc.packet.privmsg', function(EventArgs $event) {
    $event->channel->sendMessage($event->message);
});
```

This will send the exact same message it received.


**Event Args:**

* message - The message that was sent.
* user    - User object. The user that said the message.
* channel - Channel object. The channel that the message was sent to.


***

### irc.packet.notice
Triggers on a NOTICE packet.

**Example:**

```php
Event::listen('irc.packet.notice', function(EventArgs $event) {
    $event->channel->sendNotice($event->message);
});
```

This will send the exact same notice it received.


**Event Args:**

* message - The message that was sent.
* user    - User object. The user that sent the notice.


***

### irc.packet.nick
Triggers on a NICK packet.

**Example:**

```php
Event::listen('irc.packet.nick', function(EventArgs $event) {
    $channel->sendMessage($event->user->getNick() . " changed their nickname to " . $event->data);
});
```

**Event Args:**

* data    - The new nick.
* user    - User object. The user that changed its username.


//todo