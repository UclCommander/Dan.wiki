All configuration is in the `config` directory. Environment-specific configuration is located in the `.env` file. The configuration is pre-setup for Unreal and Anope IRC servers, and can be modified for other IRCd's and services.

## Setting up the .env
To begin, rename `.env.example` to `.env`, and edit the values as needed. Each value has documentation related to it.

## The mainstream config.

### commands.php
This contains all command-specific configuration options. Each value is documented. 

### dan.php
Even though each value is documented, `sudo_users` is **IMPORTANT**. If you don't set a value here, you won't be able to do anything with the bot. 

#### `sudo_users`

You can add multiple sudo users, based on `nick!user@host` strings, and use wildcards. For example, if you have multiple "sub" nicks, you could do the following:

```php
'sudo_users' => [
    'You*!youruser@yourhost.vhost'
],
```

(note: the `*` in `You*`)

BE AWARE: `You*` will match `Yourself`, `YourFace`, `YouTub`. Use wildcards wisely.


### irc.php
todo