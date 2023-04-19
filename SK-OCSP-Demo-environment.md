# About demo 
To help integration, SK offers OCSP service in demo environment. 

## Endpoints and certificates

| OCSP URL | CA Certificate Info (CN) | OCSP Signing Certificate | Notes
| ----------- | ----------- | ----------- | ----------- |
| http://demo.sk.ee/ocsp | TEST of ESTEID2018<br><br>TEST of ESTEID-SK 2015<br><br>TEST of EID-SK 2016<br><br>TEST of NQ-SK 2016<br><br>TEST of KLASS3-SK 2016<br><br>TEST of KLASS3-SK 2010  | TEST of SK OCSP RESPONDER 2020  | Since 5 April 2023 OCSP requests for Test of ESTEID2018 certificates are signed with TEST of ESTEID-SK 2018 AIA OCSP RESPONDER <YYYYMM> |


| AIA URL | CA Certificate Info (CN) | OCSP Signing Certificate | Notes
| ----------- | ----------- | ----------- | ----------- |
| http://aia.demo.sk.ee/ee-govca2018 | TEST of EE-GovCA2018 | TEST of EE-GovCA2018 AIA OCSP RESPONDER <YYYYMM> [*] | Status of certificates issued under test root EE-GovCA2018 |
| [http://aia.demo.sk.ee/esteid2018](http://aia.demo.sk.ee/) | TEST of ESTEID2018 | TEST of ESTEID-SK 2018 AIA OCSP RESPONDER <YYYYMM> | Status of certificates issued under test ESTEID-SK 2018 (test ID-cards) |
| [http://aia.demo.sk.ee/eid2016](http://aia.demo.sk.ee/) | TEST of EID-SK 2016 | TEST of EID-SK 2016 AIA OCSP RESPONDER <YYYYMM> | Status of certificates issued under test EID-SK 2016 (demo Mobile-ID and demo Smart-ID)|
| [http://aia.demo.sk.ee/nq2016](http://aia.demo.sk.ee/) | TEST of NQ-SK 2016 | TEST of NQ-SK 2016 AIA OCSP RESPONDER <YYYYMM> | Status of certificates issued under test EID-SK 2016 (demo non-qualified Smart-ID accounts)| 
| [http://aia.demo.sk.ee/esteid2015](http://aia.demo.sk.ee/) | TEST of ESTEID-SK 2015 | TEST of ESTEID-SK 2015 AIA OCSP RESPONDER <YYYYMM> | Status of certificates issued under test ESTEID-SK 2015 (demo Mobile-ID and previous generation Gemalto test Gemalto ID-cards) |
| [http://aia.demo.sk.ee/klass3-2010](http://aia.demo.sk.ee/) | TEST of KLASS3-SK 2010 | TEST of KLASS3-SK 2010 AIA OCSP RESPONDER <YYYYMM> | Status of certificates issued under test KLASS3-SK 2010 (test eSeal, Auth and Crypto certificates) | 
| [http://aia.demo.sk.ee/klass3-2016](http://aia.demo.sk.ee/) | TEST of KLASS3-SK 2016 | TEST of KLASS3-SK 2016 AIA OCSP RESPONDER <YYYYMM> | Status of certificates issued under test KLASS3-SK 2016 (test eSeal, Auth and Crypto certificates)


<br class="Apple-interchange-newline" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">

[*] AIA/OCSP signing certificate is rotated every month, so the CN field will change monthly.

