#ApiSessionId

Stores the session ID assiged by the Hive API and is used as the authentication token for any get or set requests requiring authorisation.

You should not manually edit the `ApiSessionId` after logging in.

On logout, the session is deleted from the Hive API and the `ApiSessionId` property is set to `$null`