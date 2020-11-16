Using settings

`settings.json` are stored in They are encrypted. Use transcrypt (as described in, and with the password found in 1password) to decrypt.

Database settings are stored in 1password as well. All of them are js scripts to be run by the `mongo` command. To run them, run `mongo '$database_connection_string' $script` . To find the connection string, see either "Forum Connection Strings" in 1password for production, or follow the steps below for localhost:

1. Run your local server as normal. It will have errors related to missing settings for now, that's ok
2. In a different terminal, but same directory, run `meteor mongo --url`