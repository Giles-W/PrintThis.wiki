# /API/Transact
### Method: POST
### Required: 
**Access Control:**

|Field     |Purpose            |Parameters   |Example|
|----------|-------------------|-------------|-------|
|`api_token`|Unique API Subscriber||ab234|
|`sysTraceNum`|Individual Merchant ID||88|
|`theOperator`|Identifier of the user performing the transaction||Vendor1|
|`theIdentifier`|Credential|Card Number, BLE beacon value, QR value|ABABABABA|
|`theLocation`|Transaction Origin||1002|
|`tranDate`|Date the transaction was formed|MMDD|0501|
|`tranTime`|Time the transaction was formed|HH24MISS|080000|
|`tranYear`|Year the transaction was formed|YYYY|2014|
|`theClass`|Transaction Type|Always 9001|9001|
|`theCode`|Transaction Type|One of: Open `010000`,Lock `010300`,Unlock `010200`|010000|
|`theComment`|Additional Data||Additional Data|

**Activity:**

|Field     |Purpose            |Parameters   |Example|
|----------|-------------------|-------------|-------|
|`api_token`|Unique API Subscriber||ab234|
|`sysTraceNum`|Individual Merchant ID||88|
|`theOperator`|Identifier of the user performing the transaction||Vendor1|
|`theIdentifier`|Credential|Card Number, BLE beacon value, QR value|ABABABABA|
|`theLocation`|Transaction Origin||1002|
|`tranDate`|Date the transaction was formed|MMDD|0501|
|`tranTime`|Time the transaction was formed|HH24MISS|080000|
|`tranYear`|Year the transaction was formed|YYYY|2014|
|`theClass`|Transaction Type|Always 9001|9001|
|`theCode`|Transaction Type|One of: Normal `000001`, Time/Attendance `000002`, Class Attendance `000003`|010000|
|`theComment`|Additional Data||Additional Data|
|`thePlan`|Rule Identifier|Numeric|1|

**Financial:**

|Field     |Purpose            |Parameters   |Example|
|----------|-------------------|-------------|-------|
|`api_token`|Unique API Subscriber||ab234|
|`sysTraceNum`|Individual Merchant ID||88|
|`theOperator`|Identifier of the user performing the transaction||Vendor1|
|`theIdentifier`|Credential|Card Number, BLE beacon value, QR value|ABABABABA|
|`theLocation`|Transaction Origin||1002|
|`tranDate`|Date the transaction was formed|MMDD|0501|
|`tranTime`|Time the transaction was formed|HH24MISS|080000|
|`tranYear`|Year the transaction was formed|YYYY|2014|
|`theClass`|Transaction Type|Always 0200|0200|
|`theCode`|Transaction Type|One of: Withdraw/Sale `009999`, Refund `209999`, Deposit `219999`, Inquire `319999`|010000|
|`theComment`|Additional Data||Additional Data|
|`theTranAmount`|Amount of Transaction|No decimal nor currency symbols|10000|

### Sample Payload:

Access "Open"
```
$url = "https://dev1.identi.gy:8443/API/Transact?api_token=<token>"
$body = @{
    theOperator="RossiTest";
    theIdentifier="123";
	theLocation="1002";
	tranDate="0610";
	tranTime="021400";
	tranYear="2018";
	theClass="9001";
	theCode="010000";
	theComment="RossiTesting";
	sysTraceNum="88";
}
```
Access "Lock"
```
$url = "https://dev1.identi.gy:8443/API/Transact?api_token=<token>"
$body = @{
    theOperator="RossiTest";
    theIdentifier="123";
	theLocation="1002";
	tranDate="0610";
	tranTime="021400";
	tranYear="2018";
	theClass="9001";
	theCode="010300";
	theComment="RossiTesting";
	sysTraceNum="88";
}
```
Access "Unlock"
```
$url = "https://dev1.identi.gy:8443/API/Transact?api_token=<token>"
$body = @{
    theOperator="RossiTest";
    theIdentifier="123";
	theLocation="1002";
	tranDate="0610";
	tranTime="021400";
	tranYear="2018";
	theClass="9001";
	theCode="010200";
	theComment="RossiTesting";
	sysTraceNum="88";
}
```

Financial "Withdraw" (aka sale/payment)
```
$url = "https://dev1.identi.gy:8443/API/Transact?api_token=<token>"
$body = @{
    theOperator="RossiTest";
    theIdentifier="123";
	theLocation="1002";
	tranDate="0610";
	tranTime="021400";
	tranYear="2018";
	theClass="0200";
	theCode="009999";
	theTranAmount="100";
	theComment="RossiTesting";
	sysTraceNum="88";
}
```
Financial "Deposit"
```
$url = "https://dev1.identi.gy:8443/API/Transact?api_token=<token>"
$body = @{
    theOperator="RossiTest";
    theIdentifier="123";
	theLocation="1002";
	tranDate="0610";
	tranTime="021400";
	tranYear="2018";
	theClass="0200";
	theCode="219999";
	theTranAmount="100";
	theComment="RossiTesting";
	sysTraceNum="88";
}
```
Financial "Refund"
```
$url = "https://dev1.identi.gy:8443/API/Transact?api_token=<token>"
$body = @{
    theOperator="RossiTest";
    theIdentifier="123";
	theLocation="1002";
	tranDate="0610";
	tranTime="021400";
	tranYear="2018";
	theClass="0200";
	theCode="209999";
	theTranAmount="100";
	theComment="RossiTesting";
	sysTraceNum="88";
}
```
Financial "Inquire"
```
$url = "https://dev1.identi.gy:8443/API/Transact?api_token=<token>"
$body = @{
    theOperator="RossiTest";
    theIdentifier="123";
	theLocation="1002";
	tranDate="0610";
	tranTime="021400";
	tranYear="2018";
	theClass="0200";
	theCode="319999";
	theTranAmount="";
	theComment="RossiTesting";
	sysTraceNum="88";
}
```
Activity
```
$url = "https://dev1.identi.gy:8443/API/Transact?api_token=<token>"
$body = @{
    theOperator="RossiTest";
    theIdentifier="123";
	theLocation="1002";
	tranDate="0610";
	tranTime="021400";
	tranYear="2018";
	theClass="9001";
	theCode="000000";
	thePlan="1";
	theComment="RossiTesting";
	sysTraceNum="88";
}
```

### Sample Response:
Approved:
```json
{
    "ResponseCode": "00",
    "request_id": "e172",
    "message": "Success",
    "Patron": "Developer, A",
    "HostMessage": "Human Readable APPROVE Message",
    "code": "OK"
}
```
Denied:
```json
{
    "ResponseCode": "05",
    "request_id": "e189",
    "message": "Success",
    "HostMessage": "Human Readable DENY Message",
    "code": "OK"
}
```