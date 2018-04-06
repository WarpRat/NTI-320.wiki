#NRPE testing

This wiki will describe testing connectivity between Nagios server and an NRPE client.

To test that nrpe is accessible on a client to the server:

`/usr/lib64/nagios/plugins/check_nrpe -H $client_IP`

For the lab $client_IP = 10.142.0.3

A successful test returns `NRPE v2.15`