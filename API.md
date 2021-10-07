# Trouble Shooting
한 App에서 두 가지의 다른 API를 호출할지라도 반드시 API 호출이 끝난 후 disconnect 를 하여야 함. 
> disconnect 하지 않을 경우 서로 다른 api를 호출하더라도 먼저 호출한 api의 설정이 먹히는 현상이 있음.

# API Query Parmeter Syntax

* URL "new url"
* QUERY "parameter name" "parameter value"
* HTTPHEADER "header name" "header value"
* BODY "request body text"


# API 호출하여 Auth Token 구하기 

API 호출하여 return 되는 table 을 변수처리
```
LIB CONNECT TO 'REST_API_backupSolution (custom_qlikadmin)';
RestConnectorMasterTable:
SQL SELECT 
	"id",
	"superuser",
	"administrator",
	"manager",
	"monitor",
	"ad_user",
	"target",
	"timeout",
	"auth_token",
	"vault_user",
	"source_id",
	"timestamp"
FROM JSON (wrap on) "root";

[root]:
LOAD	[id],
	[superuser],
	[administrator],
	[manager],
	[monitor],
	[ad_user],
	[target],
	[timeout],
	[auth_token],
	[vault_user],
	[source_id],
	[timestamp]
RESIDENT RestConnectorMasterTable;

Let vToken = peek('auth_token', 0, 'root');
```

# API Header Parmeter 넘기기 
WITH CONNECTION 을 사용하여 URL 과 HTTPHEADER 를 OVERRIDE
```
RestConnectorMasterTable:
SQL SELECT 
	"count",
	"total",
	"start",
	"__KEY_root",
	(SELECT 
		"app_name",
		"certify_status",
		"client_name",
		"complete",
		"database_name",
		"elapsed_time",
		"encrypted",
		"end_date",
		"files",
		"id",
		"instance_name",
		"joborder_name",
		"replication_status",
		"size",
		"start_date",
		"status",
		"speed",
		"system_name",
		"type",
		"verify_status",
		"at_risk",
		"risk_level",
		"__FK_data"
	FROM "data" FK "__FK_data")
FROM JSON (wrap on) "root" PK "__KEY_root"
WITH CONNECTION(
URL "http://10.120.1.226/api/reports/backup/failure/?",
HTTPHEADER "AuthToken" "$(vToken)"
);
```




# Support Site

https://help.qlik.com/en-US/connectors/Subsystems/REST_connector_help/Content/Connectors_REST/Load-REST-data/Load-data.htm