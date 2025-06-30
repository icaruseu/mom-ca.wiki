If the DB brokes down and you need to perform a backup, you can use the following script to invoke a backup via `client.sh`

`./client.sh -l -u admin -P [adminpassword] -x 'let $params :=<parameters><param name="output" value="export"/><param name="backup" value="yes"/><param name="incremental" value="no"/></parameters>return system:trigger-system-task("org.exist.storage.ConsistencyCheckTask", $params)'`

`-l` means: running a stand alone version of exist. No need to boot up eXist (via wrapper).