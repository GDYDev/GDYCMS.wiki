# Installation 

1. Publish project to folder as file system.

2. At web.config setup connection strings, see example:

< configuration> <connectionStrings>
<add name="DefaultConnection" connectionString="
workstation id=SQL_SERVER_ADDRESS;
packet size=4096;
user id=user;
pwd=password;
data source= SQL_SERVER_ADDRESS;
persist security info=False;
initial catalog=DATABASE_NAME" 
providerName="System.Data.SqlClient" 
/>
    
<add name="DB_GDYCMSEntities" connectionString="metadata=res://*;provider=System.Data.SqlClient;provider connection string=&quot;
data source= SQL_SERVER_ADDRESS;
initial catalog= DATABASE_NAME;
packet size=4096;persist security info=False;
user id= user;
pwd= password;MultipleActiveResultSets=True&quot;" providerName="System.Data.EntityClient" 
/>

</connectionStrings>
….

< /configuration>

3. Upload files to server

4. Attach default database file “App_Data\DB_GDYCMS.mdf” to MS SQL Server 

5. Have a fun.
