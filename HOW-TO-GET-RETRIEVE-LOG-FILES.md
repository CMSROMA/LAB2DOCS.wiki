
* Logs of the operations can be found here:

`ssh -p 50022 <your-cern-username>@localhost ls /home/dbspool/logs/mtd/int2r` (DBLOADER)

`ssh -p 50022 pbarria@localhost ls /home/dev/dbloader/logs` (OMS VM)

* We can retrieve them or just look at their content:

`ssh -p 50022 <your-cern-username>@localhost cat /home/dbspool/logs/mtd/int2r/<new-name>.xml` (DBLOADER)

`ssh -p 50022 <your-cern-username>@localhost cat /home/dev/dbloader/logs/mtd/<filename>` (OMS VM)