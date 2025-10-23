# ConnectionBouncingInfo_t
An enumeration that provides information on connection bouncing (version mismatches, permission denials, etc.).


# Summary

| Enum Value   | |
|--------------- | --------------- |
| bouncingInfo_responderBouncedDueToOldVersion| The guest's app version is too old to join; prompt to update.|
| bouncingInfo_responderBouncedDueToNewerVersion| The responder’s app version is too old compared to the guest; host needs to update.|
| bouncingInfo_responderJoinedWithOlderCode| The guest has joined with an older code version but can still join; recommend updating.|
| bouncingInfo_responderJoinedWithNewerCode| The guest has joined with a newer code version but can still join; recommend updating.|
| bouncinInfo_counterPartDeniedMe |  The counterpart denied the connection.|
| bouncinInfo_unknownReason | Unknown reason for the connection bounce. |
| bouncinInfo_timeout | Connection timed out. |

