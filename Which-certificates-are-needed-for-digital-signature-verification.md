To verify digitally signed (digitally stamped) files a system has to have configured all used root certificates, all CA certificates and also all OCSP responder certificates (expired certificates included).

The tables below should give an overview of different CA and OCSP responder combinations over time. All these certificates could be downloaded from [www.sk.ee/certs](www.sk.ee/certs).


* OK means that such combination is available.

* N/A means that such combination is not available. 


**These are the possible combinations of CA and OCSP responder certificates for files signed using ID-card, Mobile-ID, Smart-ID and SK's Validity Confirmation Service (available at http://ocsp.sk.ee).**

PS. Use scroll to see full table

<p>
  <br/>
</p>
<table>
  <colgroup>
    <col/>
    <col/>
    <col/>
    <col/>
    <col/>
    <col/>
    <col/>
    <col/>
    <col/>
    <col/>
    <col/>
  </colgroup>
  <tbody>
    <tr>
      <td rowspan="2"> <br/> </td>
      <td colspan="10" style="text-align: center;">
        <strong>CA certificate CN</strong>
      </td>
    </tr>
    <tr>
<td>ESTEID2018</td>      
<td>ESTEID-SK 2015</td>
      <td>ESTEID-SK 2011</td>
      <td>ESTEID-SK 2007</td>
      <td>ESTEID-SK</td>
      <td>EID-SK 2016</td>
      <td>EID-SK 2011</td>
      <td>EID-SK 2007</td>
      <td>EID-SK </td>
      <td>NQ-SK 2016</td>
    </tr>
    <tr>
      <td>SK OCSP RESPONDER 2011</td>
     <td>OK</td>
      <td>OK</td>
      <td>OK</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>OK</td>
      <td>OK</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>OK</td>
    </tr>
    <tr>
      <td>ESTEID-SK 2007 OCSP RESPONDER 2010</td>
     <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>OK</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
     <td>N/A</td>
    </tr>
    <tr>
      <td>ESTEID-SK 2007 OCSP RESPONDER</td>
      <td>N/A</td>
     <td>N/A</td>
      <td>N/A</td>
      <td>OK</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
     <td>N/A</td>
    </tr>
    <tr>
      <td>ESTEID-SK OCSP RESPONDER 2005</td>
      <td>N/A</td>
     <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>OK</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
     <td>N/A</td>
    </tr>
    <tr>
      <td>ESTEID-SK OCSP RESPONDER</td>
      <td>N/A</td>
     <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>OK</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
     <td>N/A</td>
    </tr>
    <tr>
      <td>EID-SK 2007 OCSP RESPONDER 2010</td>
      <td>N/A</td>
     <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>OK</td>
      <td>N/A</td>
     <td>N/A</td>
    </tr>
    <tr>
      <td>EID-SK 2007 OCSP RESPONDER</td>
      <td>N/A</td>
     <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>OK</td>
      <td>N/A</td>
     <td>N/A</td>
    </tr>
    <tr>
      <td>EID-SK OCSP RESPONDER</td>
      <td>N/A</td>
     <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>OK</td>
     <td>N/A</td>
    </tr>
  </tbody>
</table>
<p class="auto-cursor-target">
  <br/>
</p>

**These are the possible combinations of CA and OCSP responder certificates for files signed using e-Seal and SK's Validity Confirmation Service (available at http://ocsp.sk.ee).**

<p>
  <br/>
</p>
<table>
  <colgroup>
    <col/>
    <col/>
    <col/>
    <col/>
    <col/>
    <col/>
  </colgroup>
  <tbody>
    <tr>
      <td rowspan="2">
        <br/>
        <br/> </td>
      <td colspan="5" style="text-align: center;">
        <strong>CA certificate CN</strong>
      </td>
    </tr>
    <tr>
      <td>KLASS3-SK 2016</td>
      <td>KLASS3-SK 2010<br/>(valid since 2015)</td>
      <td>KLASS3-SK 2010<br/>(valid since 2011)</td>
      <td>KLASS3-SK 2010<br/>(valid since 2010)</td>
      <td>KLASS3-SK</td>
    </tr>
    <tr>
      <td>SK OCSP RESPONDER 2011 (active since 15.08.16)</td>
      <td>OK</td>
      <td>OK</td>
      <td>OK</td>
      <td>OK</td>
      <td>N/A</td>
    </tr>
    <tr>
      <td>KLASS3-SK 2010 OCSP RESPONDER</td>
      <td> N/A</td>
      <td>OK</td>
      <td>OK</td>
      <td>OK</td>
      <td>N/A</td>
    </tr>
    <tr>
      <td>KLASS3-SK OCSP RESPONDER 2009</td>
      <td> N/A</td>
      <td> N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>OK</td>
    </tr>
    <tr>
      <td>KLASS3-SK OCSP RESPONDER (valid since 2006 )</td>
      <td> N/A</td>
      <td> N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>OK</td>
    </tr>
    <tr>
      <td>KLASS3-SK OCSP RESPONDER (valid since 2003)</td>
      <td> N/A</td>
      <td> N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>OK</td>
    </tr>
  </tbody>
</table>
<p class="auto-cursor-target">
  <br/>
</p>