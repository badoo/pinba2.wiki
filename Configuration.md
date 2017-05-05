These are options that go in my.cnf.

# pinba_address
Address to listen for UDP packets on.<br>
Default: 0.0.0.0 (aka - all interfaces present)


# pinba_port
Port to listen for UDP packets on.<br>
Default: 3002

# pinba_default_history_time_sec
Default aggregation time_window for all reports. This value is used if you use "default_history_time" as time window in report configuration.<br>
Default: 60 (seconds)

# udp_reader_threads
Number of UDP reader threads, default is usually enough here.<br>
Default: 4<br>
Max: 16

# repacker_threads
Number of internal packet-repack threads, default is usually enough here.<br>
Try tunning higher if stats udp_batches_lost is > 0.<br>
Default: 4<br>
Max: 16


