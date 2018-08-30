IoT Package Service Discovery Metadata
=================

Metadata in this query response have two formats
- Data packets with names directly TLV encoded in content 
- Prefixes with placeholders (for variables) in it, and a placeholder description block following to demonstrate valid value types and ranges 

Directly Encoded Subprefixes
-------------
Subprefix is the name start from the component after the service name.

Example:
- `/ucla/cs/397/sensor-bedroom/temperatue/read/celsius` is a served prefix by identity `/sensor-bedroom`, under service name `/temperatue`. The encoded part would only include `/read/celsius`.
- A directly prefixes packet when interest filter hear `/sensor-bedroom/temperature/query` could contain following subprefixes.
```
                        -----------------------------------------------------------
                        | Name:   /ucla/cs/397/sensor-bedroom/temperature/query/v3  |
                        |-----------------------------------------------------------|
                        |   Content:                                                |
                        |           /read/celsius                                   |
                        |           /read/fahrenheit                                |
                        |           /root/reboot                                    |
                        |           /root/mode/sleep                                |
                        |-----------------------------------------------------------|
                        |   Signature:                                              |
                        |           by CKpri                                        |
                        -----------------------------------------------------------
```
Placeholder Description
-------------