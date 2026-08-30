    13→- Python 3
    14→- click==6.6
    15→- requests==2.10.0
    16→- boto3==1.9.73
    17→- arrow==0.8.0
    18→- asyncio==3.4.3
    19→
    20→Install
    21→-------
    22→```bash
    23→pip install uwsgi-cloudwatch
    24→```
    25→
    26→Run
    27→---
    28→First, run uWSGI as you would normally, but add the `--stats` flag with a target port along with the `--stats-http` flag to enable serving your stats over HTTP.
    29→
    30→```bash
    31→uwsgi --http :9090 --wsgi-file foobar.py --stats :9091 --stats-http
    32→```
    33→
    34→Then, point `uwsgi-cloudwatch` to your stats server and specify a CloudWatch namespace:
    35→
    36→```bash
    37→uwsgi-cloudwatch http://localhost:9091 --namespace "Foo/Bar/Baz"
    38→```
    39→
    40→By default, uwsgi-cloudwatch will report metrics every minute. If you wanted to report every 5 minutes:
    41→
    42→```bash
    43→uwsgi-cloudwatch http://localhost:9091 --namespace "Foo/Bar/Baz" --frequency 300
    44→```
    45→
    46→To set the region, use `--region`
    47→```bash
    48→uwsgi-cloudwatch http://localhost:9091 --region eu-west-1
    49→```
    50→
    51→Metrics
    52→-------
    53→uWSGI Stats Server [exposes stats](http://uwsgi-docs.readthedocs.io/en/latest/StatsServer.html#the-uwsgi-stats-server) that are made available as metrics:
    54→
    55→### Workers
    56→- WorkerCount
    57→- WorkerIdleCount
    58→- WorkerBusyCount
    59→- WorkerAcceptingCount
    60→- WorkerRequestsCount
    61→- WorkerDeltaRequestsCount
    62→- WorkerAverageResponseTimeMilliseconds
    63→- WorkerExceptionsCount
    64→- WorkerHarakiriCount
    65→- WorkerSignalsCount
    66→- WorkerRssBytes
    67→- WorkerVszBytes
    68→- WorkerRunningTimeMilliseconds
    69→- WorkerCoreCount
    70→- WorkerCoreInRequestCount
    71→- WorkerCoreStaticRequestsCount
    72→- WorkerCoreRoutedRequestsCount
    73→- WorkerCoreWriteErrorsCount
    74→- WorkerCoreReadErrorsCount
    75→
    76→### Locks
    77→- LocksUser0Count
    78→- LocksFilemonCount
    79→- LocksTimerCount
    80→- LocksRbTimerCount
    81→- LocksCronCount
    82→- LocksRpcCount
    83→- LocksSnmpCount
    84→
    85→### Sockets
    86→- SocketCount
    87→- SocketQueueCount
    88→- SocketMaxQueueCount
    89→- SocketSharedCount
    90→- SocketCanOffloadCount
    91→
    92→### Misc.
    93→- SignalQueueCount
    94→- LoadCount
    95→
    96→All metric names are prefixed with "uWSGI" by default, but you can also assign your own prefix:
    97→
    98→```bash
    99→uwsgi-cloudwatch http://localhost:9091 --namespace "Foo/Bar/Baz" --metric-prefix "QuxCorge"
    100→```
    101→
