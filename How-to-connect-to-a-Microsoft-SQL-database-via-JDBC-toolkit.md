# How to connect to a Microsoft SQL database via JDBC toolkit

This document describes a step by step instruction to connect to a Microsoft SQL database via JDBC toolkit and insert/select rows into/from database.

## 1 - Download the Microsoft SQL jdbc driver (sqljdbc_8.2.0.0_enu.tar.gz) from:
https://docs.microsoft.com/en-us/sql/connect/jdbc/download-microsoft-jdbc-driver-for-sql-server?view=sql-server-ver15
Copy `mssql-jdbc-8.2.0.jre11.jar` in opt directory in your SPL project
```
tar -xzvf sqljdbc_8.2.0.0_enu.tar.gz
cp mssql-jdbc-8.2.0.jre11.jar $HOME/workspace/JdbcMssql/opt
```
## 2 - Create a database in your MS SQL 
```
login in you MS SQL sever start the sqlplus

sqlcmd -U sa -P mssql_password
1> CREATE DATABASE STREAMS
2> GO
```
## 3- Create a SPL project in your Streams server
For example in $HOEM/workspace/JdbcMssql
```
$HOEM/workspace/JdbcMssql/application/JdbcMssql.spl
$HOEM/workspace/JdbcMssql/Makefile
$HOEM/workspace/JdbcMssql/opt/mssql-jdbc-8.2.0.jre11.jar
```
## 4- Create a Mekefile
```
.PHONY: all distributed clean 

JDBC_TOOLKIT_INSTALL = $(STREAMS_INSTALL)/toolkits/com.ibm.streamsx.jdbc

SPLC_FLAGS ?= -a
SPLC = $(STREAMS_INSTALL)/bin/sc

SPL_CMD_ARGS ?= --data-directory=data -t $(JDBC_TOOLKIT_INSTALL)
SPL_MAIN_COMPOSITE = application::JdbcMssql


all: distributed

distributed:
	JAVA_HOME=$(STREAMS_INSTALL)/java $(SPLC) $(SPLC_FLAGS) -M $(SPL_MAIN_COMPOSITE) $(SPL_CMD_ARGS)

clean: 
	$(SPLC) $(SPLC_FLAGS) -C -M $(SPL_MAIN_COMPOSITE)
	rm -rf output
```


## 5- Create a SPL file

```
/*******************************************************************************
* Copyright (C) 2020 International Business Machines Corporation
* All Rights Reserved
*******************************************************************************/

/*******************************************************************************
 * JdbcMssql demonstrates how to connect to a MS SQL database and insert/select 
 * data into/from database using JDBCRun operator.
 * 
 * To connect to database, the following parameters need to be specified:
 * jdbcDriverLib: the jdbc driver library (download the jdbc driver and store it in opt folder:
 * opt/mssql-jdbc-8.2.0.jre8.jar
 * jdbcClassName: The class name for mssql jdbc driver com.microsoft.sqlserver.jdbc.SQLServerDriver
 * jdbcUrl: The database URL. (jdbc:sqlserver://<server:port;databaseName=db_name)
 * e.g. jdbcUrl", "jdbc:sqlserver://my_mssql.ibm.com:1433;databaseName=STREAMS;"
 * jdbcUser: The database user on whose behalf the connection is being made.
 * jdbcPassword: the user’s password.
 * 
 * In the SPL sample:
 * "dropTable" drop table if exists
 * "createTable" create a new table via statementAttr
 * "insert" operator demonstrates how to run SQL statement with parameter markers 
 * via statement/statementParamAttrs parameters
 * "select" operator demonstrates how to run SQL statement from stream attribute via 
 * statement/statementParamAttrs parameters
 * 
 *******************************************************************************/
namespace application ;

use com.ibm.streamsx.jdbc::* ;
use com.ibm.streamsx.jdbc.types::* ;

composite JdbcMssql
{
    param
        expression<rstring> $jdbcDriverLib : getSubmissionTimeValue("jdbcDriverLib", "opt/mssql-jdbc-8.2.0.jre8.jar") ;
        expression<rstring> $jdbcClassName : getSubmissionTimeValue("jdbcClassName", "com.microsoft.sqlserver.jdbc.SQLServerDriver") ;
        expression<rstring> $jdbcUrl : getSubmissionTimeValue("jdbcUrl", "jdbc:sqlserver://mymssql.ibm.com:1433;databaseName=STREAMS;") ;
        expression<rstring> $jdbcUser : getSubmissionTimeValue("jdbcUser", "sa") ;
        expression<rstring> $jdbcPassword : getSubmissionTimeValue("jdbcPassword", "mssql_password") ;
    type
        insertSchema = int32 ID, rstring NAME, int32 AGE ;
        selectSchema = int32 ID, rstring NAME, int32 AGE ;
        resultSchema = rstring RESULT;
    graph
 
        stream<rstring drop_sql> dropTableStatement = Beacon()
        {
            param
                iterations : 1u ;
                initDelay : 1.0;
            output
                dropTableStatement : drop_sql = "DROP TABLE IF EXISTS MSSQL_TABLE";
        }

        stream<resultSchema> dropTable = JDBCRun(dropTableStatement)
         {
            param
                jdbcDriverLib : $jdbcDriverLib ;
                jdbcClassName : $jdbcClassName ;
                jdbcUrl : $jdbcUrl ;
                jdbcUser : $jdbcUser ;
                jdbcPassword : $jdbcPassword ;
                statementAttr : drop_sql;
        }

        stream<rstring drop_sql> createTableStatement = Beacon()
        {
            param
                iterations : 1u ;
                initDelay : 3.0;
            output
                createTableStatement : drop_sql = "CREATE TABLE MSSQL_TABLE (ID INTEGER, NAME CHAR(20), AGE INTEGER)";
        }

        stream<resultSchema> createTable = JDBCRun(createTableStatement)
         {
            param
                jdbcDriverLib : $jdbcDriverLib ;
                jdbcClassName : $jdbcClassName ;
                jdbcUrl : $jdbcUrl ;
                jdbcUser : $jdbcUser ;
                jdbcPassword : $jdbcPassword ;
                statementAttr : drop_sql;
        }



        stream<insertSchema> createData = Beacon()
        {
            param
                iterations : 30u ;
                initDelay : 5.0;
            output
                createData : ID =(int32) IterationCount(), 
                            NAME ="NAME_" + (rstring)((int32) IterationCount() * 2),
                            AGE =((int32) IterationCount() * 4) ;
        }

        () as Print_creteData = Custom(createData)
        {
            logic
                onTuple createData : printStringLn("Created data : " + (rstring)createData);
        }

        stream<insertSchema> insert = JDBCRun(createData)
        {
            param
                jdbcDriverLib : $jdbcDriverLib ;
                jdbcClassName : $jdbcClassName ;
                jdbcUrl : $jdbcUrl ;
                jdbcUser : $jdbcUser ;
                jdbcPassword : $jdbcPassword ;
                statement : "INSERT INTO MSSQL_TABLE (ID, NAME, AGE) VALUES (?, ?, ?)" ;
                statementParamAttrs : "ID, NAME, AGE" ;
        }
        
        stream<insertSchema> creteSelectStreams = Beacon()
        {
            param
                iterations : 30u ;
                initDelay : 15.0;
            output
                creteSelectStreams : ID =(int32) IterationCount(), 
                            NAME ="NAME_" + (rstring)((int32) IterationCount() * 2),
                            AGE =((int32) IterationCount() * 4) ;
        }

        stream<insertSchema> select = JDBCRun(creteSelectStreams)
        {
            param
                jdbcDriverLib : $jdbcDriverLib ;
                jdbcClassName : $jdbcClassName ;
                jdbcUrl : $jdbcUrl ;
                jdbcUser : $jdbcUser ;
                jdbcPassword : $jdbcPassword ;
                statement : "SELECT ID, NAME, AGE FROM MSSQL_TABLE WHERE ID=? OR NAME = ? OR AGE = ?" ;
                statementParamAttrs : "ID, NAME, AGE" ;
        }


        () as PrintSelectedRows = Custom(select)
        {
            logic
                onTuple select : printStringLn("Selected rows " +(rstring) select) ;
        }

  
    }
```

