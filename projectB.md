<script type="text/javascript" async
  src="https://cdnjs.cloudflare.com/ajax/libs/mathjax/2.7.4/latest.js?config=TeX-MML-AM_CHTML">
</script>
<script type="text/x-mathjax-config">
MathJax.Hub.Config({
  tex2jax: {inlineMath: [['$','$'], ['\\(','\\)']]}
});
</script>

<style>
#newspaper-b{font-family:"Lucida Sans Unicode", "Lucida Grande", Sans-Serif;font-size:12px;width:480px;text-align:left;border-collapse:collapse;border:1px solid #69c;margin:20px;}
#newspaper-b th{font-weight:normal;font-size:14px;color:#039;padding:15px 10px 10px;}
#newspaper-b tbody{background:#e8edff;}
#newspaper-b td{color:#669;border-top:1px dashed #fff;padding:10px;}
#newspaper-b tbody tr:hover td{color:#339;background:#d0dafd;}
</style>

<p class="block">
  <span class="image right">
    <img src="images/eso1325a.jpg" alt="ALMA (ESO/NAOJ/NRAO)/Nienke van der Marel">
    <small class="text-muted">Credit: ESO/L. Calçada</small>
  </span>
</p>

<p>
<table id="newspaper-b" summary="Overview Table Numerics">
 <thead>
  <tr>
   <th scope="col">Parameter</th>
   <th scope="col">Value</th>
   <th scope="col">Units</th>
  </tr>
 </thead>
 <tfoot>
  <tr>
   <td colspan="5"><em>Overview of the code details used to perform the numerical analysis of Transition Discs presented in this Project Area.</em></td>
  </tr>
 </tfoot>
 <tbody>
  <tr>
   <td>Code</td>
   <td><a href="http://plutocode.ph.unito.it/" target="_blank">PLUTO</a></td>
   <td><a href="http://adsabs.harvard.edu/abs/2007ApJS..170..228M" target="_blank">Mignone et al., 2007</a></td>
  </tr>
  <tr>
   <td>Coordinate system</td>
   <td>2D spherical</td>
   <td>$r - \theta$</td>
  </tr>
  <tr>
   <td>Physical range</td>
   <td>$0.33$-$1000$</td>
   <td>au</td>
  </tr>
  <tr>
   <td></td>
   <td>$0.005$-$\pi/2$ </td>
   <td>rad</td>
  </tr>  
  <tr>
   <td>Numerical resolution</td>
   <td>$412$</td>
   <td>log spaced (l+)</td>
  </tr>
  <tr>
   <td></td>
   <td>$160$ </td>
   <td>log spaced (l-)</td>
  </tr>
  <tr>
   <td>$\log_{10}{L_\mathrm{X}}$</td>
   <td>$28.3, 29.3, 29.8, 30.3, 31.3, 31.8$</td>
   <td>erg/s</td>
  </tr>
  <tr>
   <td>Inner hole radii</td>
   <td>$0,4.6,14.1,21.2,30.3$</td>
   <td>au</td>
  </tr>
 </tbody>
</table>
</p>

<p class="block">
    <ul type="square">
        <li><a href="https://github.com/RU-TD/RU-TD.github.io/wiki/Data/data.0400.dbl.h5" target="_blank">Primordial Disc sctruture</a></li>
        <li><a href="https://github.com/RU-TD/RU-TD.github.io/wiki/Data/pluto.ini" target="_blank">Parameters file for PLUTO</a> </li>
    </ul>
</p>