Below you can find descriptions of all the changes and additions that have been made in different versions of the service.

* Test-service: http://aia.demo.sk.ee/...  Please check the exact URL from certificate 
* Production service: http://aia.sk.ee/... Please check the exact URL from certificate

Always use the URL corresponding to CA. Each CA has different URL.

OCSP response and also CA certificate profiles are available at https://sk.ee/en/repository/profiles/

* In brackets are the references to the SK internal task identifiers related to the change

|Version	|Published	|Changelog|
|:--------------|:--------------|:-----|
|  | 15.02.2023 | Added support for nonce extension for ESTEID2015 |
| 2.6.6.115 | 15.02.2023 | Updated service version from 2.6.6.114 to 2.6.6.115   |
|  | 17.10.2019   | Added support for nonce extension for EID-SK 2016 and NQ-SK 2016|
|  | 14.11.2018   | Updated OCSP response profiles for ESTEID-SK 2011, ESTEID-SK 2015, EID-SK 2011, EID-SK 2016, NQ-SK 2016, added support for UseArchiveCutoff and Extended Revoked Definition extensions|
| 2.6.3  | 09.11.2018   | Logging improvements (OO-105)<br /> Support for RFC6960 (OO-107, OO-108)|
|       2.6.2      | 24.10.2018	| Added support for nonce extension for ESTEID2018 and EE-GOVCA2018 (OO-104)| 
|             | 25.09.2018	| Added support for EE-GOVCA2018| 
|  2.6.1             | 11.10.2018	|Support for UseArchiveCutoff and Extended Revoked Definition extensions for ESTEID2018 <br /> Memory usage improvements (OO-82, OO-13, OO-65) <br /> Support for RFC6960 (OO-61, OO-77, OO-51, OO-28)<br />  Signing algorithm selection from request  (OO-60, OO-52)<br /> Bug fixes (OO-45, OO-8)|
|      2.5.3         | 28.06.2018	|Added support for ESTEID2018 (OO-97)| 