# TopConnect (TC)
## Version: 1.1.1;
## Installation
Install our module (top connect) using the PyPi package `pip install topconnect==1.1.1`
## Documentation
Documentation on using the module at the link "[topconnect documentation](https://package.npaw.ru/topconnect)"
## Example
### Connecting the module
`from topconnect import QueryRead as QR`
### Data base dictionary
`DATA = {
"sqlite":[{"dbFile:"/your/path/db.db"}],
"mysql":[{"host":"localhost","port":3306,"user":"YOUR LOGIN","password":"YOUR PASSWORD","database":"YOUR DATA BASE NAME"}]
}`
### Connection parameters
`DATA_BASE_TABELS = QR("YOUR DATA BASE", DATA).DATA_BASE_TABELS`