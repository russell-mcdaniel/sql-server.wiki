Configure the Docker container for SQL Server.

1. **Configure the `sa` password.**

   Create a file named `mssql-password.env` under `/platform/docker/config`.

   Add the following line to the file replacing `{password}` with a strong password for the `sa` account for the SQL Server instance.

   ```
   SA_PASSWORD={password}
   ```

   **NOTE:** This file is included in `.gitignore` so that the password is not included in the repository.

1. **Start the container.**

   From a PowerShell command prompt, start the container:

   ```
   > .\Start.ps1
   ```

   The SQL Server instance is exposed on its default port (`1433`). You can connect to it using SQL Server Management Studio or your preferred client using the administrator account (`sa`) and the password configured in the previous step.

1. **Configure data volume permissions.**

   The container uses custom volumes and configures custom paths for SQL Server within those volumes. The former helps preserve data across container instances. The latter prevents a path conflict during creation of the SQL Server system databases when using a custom volume configuration.

   Finally, to be able to create databases, the SQL Server process user must be granted ownership of the `mssql` folder and its children on the custom volume.

   From a PowerShell command prompt, execute this command:

   ```
   > docker exec -u 0 learning-sql-server-mssql-1 bash -c "chown -Rv mssql /var/opt/demo/mssql"
   ```