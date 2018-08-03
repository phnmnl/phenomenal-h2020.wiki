<p>By <strong>Carles Foguet</strong>, <strong>Effrosyni Karakitsou</strong>, <strong>Pedro de Atauri</strong> and <strong>Marta Cascante</strong> (last updated: 2018-07-28)</p>
<p>The following table contains case studies from literature and databases <a href="https://www.ncbi.nlm.nih.gov/pubmed/25731751" rel="nofollow"><sup>13</sup>C tracer data based on mass spectrometry</a>, which are applied for estimation of internal fluxes according to the principles of <a href="https://www.ncbi.nlm.nih.gov/pubmed/25531408" rel="nofollow"><sup>13</sup>C Metabolic Flux Analysis</a> (<sup>13</sup>C-MFA). Each case corresponds to our free interpretation and adaptation of the data provided by the original authors. The different case-studies are organized around three models of central metabolism:</p> 
<ul>
<li><b>1</b>. <a href="https://github.com/pdeatauri/case_studies_workflow_for_fluxomics/blob/master/models/central_metabolism_mammals.xlsx" rel="nofollow">Mammals</a> (human and hamster). </li>
<li><b>2</b>. <a href="https://github.com/pdeatauri/case_studies_workflow_for_fluxomics/blob/master/models/central_metabolism_yeast.xlsx" rel="nofollow">Yeast</a> (<i>Sacharomyces cerevisiae</i>).</li>
<li><b>3</b>. <a href="https://github.com/pdeatauri/case_studies_workflow_for_fluxomics/blob/master/models/central_metabolism_bacteria.xlsx" rel="nofollow">Bacteria</a> (<i>Escherichia coli</i>).</li>
</ul>
<p>These models are provided as templates to be used in new analyses. They follow the nomenclature conventions in the <a href="http://bigg.ucsd.edu/" rel="nofollow">BIGG Models</a> data base for genome-scale models: <a href="https://www.ncbi.nlm.nih.gov/pubmed/?term=29457794">Recon3D</a> for human; <a href="https://www.ncbi.nlm.nih.gov/pubmed/?term=27883890">iCHOv1</a> for hamster; <a href="https://www.ncbi.nlm.nih.gov/pubmed/?term=19321003">iMM904</a> for <i>Sacharomyces cerevisiae</i>; and <a href="https://www.ncbi.nlm.nih.gov/pubmed/?term=29020004">iML1515</a> for <i>Escherichia coli</i></b>. This permits the integration of <sup>13</sup>C-MFA studies with genome-scale models, by adding the results of <sup>13</sup>C-MFA as flux constraints to genome-scale metabolic models.</p> 

<table width="100%" border="1" cellpadding="2" cellspacing="2" style="font-family:Georgia, Garamond, Serif; font-size:11px; color:blue;fontstyle:italic; border-color: #BCBCBC; border-style: solid; background-color: #ccffff;">
  <tr><!-- Row 1 -->
     <th style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #727EBC;" align="center" >Reference</th><!-- Col 1 -->
	 <th style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #727EBC;" align="center" ></th><!-- Col 2 -->
     <th style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #727EBC;" align="center" >Organism/Tissue/Cell line</th><!-- Col 3 -->
     <th style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #727EBC;" align="center" >13C data</th><!-- Col 7 -->
     <th style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #727EBC;" align="center" >Labelled substrates and products</th><!-- Col 8 -->
     <th style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #727EBC;" align="center" >Suggested escher map</th><!-- Col 9 -->
     <th style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #727EBC;" align="center" >Required input files</th><!-- Col 11 -->
  </tr>
  <tr><!-- Row 2 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://www.ebi.ac.uk/metabolights/MTBLS412">Metabolights MTBLS412</a></td><!-- Col 1 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" >-</td><!-- Col 2 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" >Human HUVEC cells (hypoxia)</td><!-- Col 3 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" >Raw data</td><!-- Col 6 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" >Glc to Rib, Glycogen, Lac</td><!-- Col 7 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://github.com/pdeatauri/case_studies_workflow_for_fluxomics/blob/master/MTBLS412/MTBLS412_map.json">map</a></td><!-- Col 8 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://github.com/pdeatauri/case_studies_workflow_for_fluxomics/tree/master/MTBLS412">files</a></td><!-- Col 10 -->
  </tr>
  <tr><!-- Row 3 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://www.ncbi.nlm.nih.gov/pubmed/29922569">PMID29922569</a></td><!-- Col 1 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://doi.org/10.5702/massspectrometry.A0067">doi</a></td><!-- Col 2 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" >Human MCF-7 breast carcinoma cells (Control)</td><!-- Col 3 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" >Corrected data</td><!-- Col 8 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" >Gln, Glc to 3PG, Asp, Pyr, Ala</td><!-- Col 6 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://github.com/escher/community-maps/blob/master/RECON1/RECON1.Glycolysis%20TCA%20PPP.json">map</a></td><!-- Col 8 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://github.com/pdeatauri/case_studies_workflow_for_fluxomics/tree/master/PMID29922569">files</a></td><!-- Col 10 -->
  </tr>
  <tr><!-- Row 4 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://www.ncbi.nlm.nih.gov/pubmed/?term=27110360">PMID27110360</a></td><!-- Col 1 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://doi.org/10.1186/s40170-016-0150-z">doi</a></td><!-- Col 2 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" >Human lung adenocarcinoma A549 cells (21%O2)</td><!-- Col 3 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" >Corrected data</td><!-- Col 8 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" >Glc, Gln to Mal, N-acetyl-Asp, Cit, AMP, Glu</td><!-- Col 6 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://github.com/escher/community-maps/blob/master/RECON1/RECON1.Glycolysis%20TCA%20PPP.json">map</a></td><!-- Col 8 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://github.com/pdeatauri/case_studies_workflow_for_fluxomics/tree/master/PMID27110360">files</a></td><!-- Col 9 -->
  </tr>
  <tr><!-- Row 5 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://www.ncbi.nlm.nih.gov/pubmed/?term=27379180">PMID27379180</a></td><!-- Col 1 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://doi.org/10.1186/s40170-016-0153-9">doi</a></td><!-- Col 2 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" >Human pancreatic ductal adenocarcinoma PANC1 cell line
 (TNF-alpha)</td><!-- Col 3 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" >Corrected data</td><!-- Col 8 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" >Glc to Pyr, Cit</td><!-- Col 6 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://github.com/escher/community-maps/blob/master/RECON1/RECON1.Glycolysis%20TCA%20PPP.json">map</a></td><!-- Col 8 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://github.com/pdeatauri/case_studies_workflow_for_fluxomics/tree/master/PMID27379180">files</a></td><!-- Col 9 -->
  </tr>
  <tr><!-- Row 6 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://www.ncbi.nlm.nih.gov/pubmed/?term=24773761">PMID24773761</a></td><!-- Col 1 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://doi.org/10.1186/1752-0509-8-50">doi</a></td><!-- Col 2 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" >Cricetulus griseus CHO-K1 cell line (Compartimentation)</td><!-- Col 3 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" >Corrected data</td><!-- Col 8 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" >Glc to Asp, Glu, Gly, Ser</td><!-- Col 6 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://github.com/escher/community-maps/blob/master/RECON1/RECON1.Glycolysis%20TCA%20PPP.json">map</a></td><!-- Col 8 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://github.com/pdeatauri/case_studies_workflow_for_fluxomics/tree/master/PMID24773761">files</a></td><!-- Col 9 -->
  </tr>
  <tr><!-- Row 7 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://www.ncbi.nlm.nih.gov/pubmed/?term=27761435">PMID27761435</a></td><!-- Col 1 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://doi.org/10.3389/fbioe.2016.00076">doi</a></td><!-- Col 2 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" >Saccharomyces cerevisiae WRY2 (Base strain - glucose)</td><!-- Col 3 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" >Corrected data</td><!-- Col 8 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" >Glc to Gly, Ala, Val, Thr, Leu, Ile, Asn, Glu, Gln, Arg, Phe, Tyr</td><!-- Col 6 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://github.com/escher/community-maps/blob/master/iMM904/iMM904.Central%20carbon%20metabolism.json">map</a></td><!-- Col 8 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://github.com/pdeatauri/case_studies_workflow_for_fluxomics/tree/master/PMID27761435">files</a></td><!-- Col 9 -->
  </tr>
  <tr><!-- Row 8 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://www.ncbi.nlm.nih.gov/pubmed/?term=16269086">PMID16269086</a></td><!-- Col 1 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://doi.org/10.1186/1475-2859-4-30">doi</a></td><!-- Col 2 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" >Saccharomyces cerevisiae (Purely oxidative growth)</td><!-- Col 3 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" >Corrected data</td><!-- Col 8 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" >Glc to Ala, Gly, Ser, Thr, Asp, Arg, Phe, Tyr, Glu</td><!-- Col 6 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://github.com/escher/community-maps/blob/master/iMM904/iMM904.Central%20carbon%20metabolism.json">map</a></td><!-- Col 8 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://github.com/pdeatauri/case_studies_workflow_for_fluxomics/tree/master/PMID16269086">files</a></td><!-- Col 9 -->
  </tr>
  <tr><!-- Row 9 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://www.ncbi.nlm.nih.gov/pubmed/?term=29142823">PMID29142823</a></td><!-- Col 1 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://doi.org/10.1016/j.meteno.2016.06.001">doi</a></td><!-- Col 2 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" >Escherichia coli K12 MG1655 ([0:8:2])</td><!-- Col 3 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" >Corrected data</td><!-- Col 8 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" >Glc to Ala, Ser, Thr, Tyr</td><!-- Col 6 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://github.com/escher/community-maps/blob/master/e_coli_core/e_coli_core.Core%20metabolism.json">map</a></td><!-- Col 8 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://github.com/pdeatauri/case_studies_workflow_for_fluxomics/tree/master/PMID29142823">files</a></td><!-- Col 9 -->
  </tr>
  <tr><!-- Row 10 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://www.ncbi.nlm.nih.gov/pubmed/?term=24957033">PMID24957033</a></td><!-- Col 1 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://doi.org/10.3390/metabo4020408">doi</a></td><!-- Col 2 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" >Escherichia coli K12 MG1655 (FAAs)</td><!-- Col 3 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" >Corrected data</td><!-- Col 8 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" >Glc to Ala, Asp, Glu, Phe, Gly, Val, Tyr, Thr</td><!-- Col 6 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://github.com/escher/community-maps/blob/master/e_coli_core/e_coli_core.Core%20metabolism.json">map</a></td><!-- Col 8 -->
     <td style="border-color : #BCBCBC #BCBCBC #BCBCBC #BCBCBC; border-style: solid; background-color: #ccffff;" align="center" ><a href="https://github.com/pdeatauri/case_studies_workflow_for_fluxomics/tree/master/PMID24957033">files</a></td><!-- Col 9 -->
  </tr>
</table>
complete analysis using [Ramid](https://github.com/phnmnl/phenomenal-h2020/wiki/Ramid), [Midcor](https://github.com/phnmnl/phenomenal-h2020/wiki/Midcor), [Iso2flux](https://github.com/cfoguet/iso2flux) and [escher-fluxomics](https://github.com/phnmnl/container-escher-fluxomics)
<p>The files required to run each example in the workflow for fluxomics are provided in the last column. There are several possible workflows depending on the selected combination of programs. Among them, two ways of applying the workflow for fluxomics:</p>
<ul>
<li>Starting with <b>raw data</b>. This corresponds to the example used in the <a href="https://github.com/phnmnl/phenomenal-h2020/wiki/fluxomics-workflow">fluxomics workflow tutorial</a> and includes a complete analysis using [Ramid](https://github.com/phnmnl/phenomenal-h2020/wiki/Ramid), [Midcor](https://github.com/phnmnl/phenomenal-h2020/wiki/Midcor), [Iso2flux](https://github.com/cfoguet/iso2flux) and [escher-fluxomics](https://github.com/phnmnl/container-escher-fluxomics).</li>
<li>Starting with <b>corrected data</b> obtained from literature. The applications of <i>Ramid</i> and <i>Midcor</i> are not required, and the workflow must be edited to be like this:</li>
</ul>
<img src="./images/workflow2.png">
<p>For visualizations of the maps of central metabolism, <i>escher-fluxomics</i> take advantage of the web-based tool <a href="https://escher.github.io/">Escher</a> and maps available in the <a href="https://github.com/escher/community-maps/">community-maps repository for Escher</a>.</p> 
<p><i>Iso2flux</i> is based on a heuristic optimization and, accordingly, complex systems as those presented here might require to run several times the workflow with <i>Iso2flux</i> until a succesful fitting is obtained</p>


<p><a name="user-content-4"></a></p>
<h2>
<a id="user-content-4-acknowledgements" class="anchor" href="https://github.com/phnmnl/phenomenal-h2020/wiki/fluxomics-workflow#4-acknowledgements" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Acknowledgements</h2>
<p><strong>Carles Foguet</strong>, <strong>Effrosyni Karakitsou</strong>, <strong>Pedro de Atauri</strong> and <strong>Marta Cascante</strong> (<a href="https://www.ub.edu" rel="nofollow">Universitat de Barcelona</a>); <strong>Pablo Moreno</strong> and <strong>Namrata Kale</strong> (<a href="https://www.ebi.ac.uk/" rel="nofollow">EMBL-EBI</a>). The data covering these case studies were first collected by <strong>Arathi Raghunath</strong> and <strong>Usha Mahadevan</strong> (<a href="http://www.molecularconnections.com/" rel="nofollow">Molecular Connections</a>) and then interpreted and adapted by <strong>Pedro de Atauri</strong>.</p>
<p></p>
