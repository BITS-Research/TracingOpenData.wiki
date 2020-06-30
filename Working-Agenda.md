### Review work in 2017
### Data collection
* Sort out [portals](https://github.com/BITS-Research/TracingOpenData/blob/OGD-2020/Data%20collection/OGD2020_%20portals.xlsx)
<table>
<tr>
<th>data.gov</th>  
<th></th>                                        
<th>313</th>  
<th>obtained from data.gov; </th>      
</tr>
<tr>
<th></th>  
<th>- not specific to one particular government or agency</th>                                        
<th>9</th>  
<th>according to 2017 paper, limit the research scope;</th>      
</tr>
<tr>
<th></th>  
<th>+ data.gov itself</th>                                        
<th>1</th>  
<th>according to 2017 paper;</th>      
</tr>
<tr>
<th></th>  
<th>+ Taiwan</th>                                        
<th>1</th>  
<th> according to 2017 paper;</th>      
</tr>
<tr>
<th>full-list</th>  
<th></th>                                        
<th>306</th>  
<th></th>      
</tr>		         
</table>	
<br>                         
* Build search terms<br>
1. Use [python](https://github.com/BITS-Research/TracingOpenData/blob/OGD-2020/Data%20collection/search%20terms/searth%20terms.py) to get the portals in full-list.xlsx<br>
2. Build [search terms](https://github.com/BITS-Research/TracingOpenData/tree/OGD-2020/Data%20collection/search%20terms) according to different rules and length limits of the three Databases.<br>
* Conduct search(6.27)

### Data cleaning
* Filter Rules: 
1. Language: English;
2. Type: Journal article or Conference paper
3. Time: 2018, 2019, 2020
<table>
<tr>
<th>Database</th>
<th></th>
<th>Amount</th>
</tr>
<tr>
<th>Scopus</th>
<th>-data.gov</th>
<th>4775</th>
</tr>
<tr>
<th>Scopus</th>
<th>+data.gov</th>
<th>1602</th>
</tr>
<tr>
<th>IEEE</th>
<th></th>
<th>10</th>
</tr>
<tr>
<th>Scopus</th>
<th></th>
<th>477</th>
</tr>
<tr>
<th>Sum</th>
<th></th>
<th>6964</th>
</tr>
<tr>
<th>Remove deplicate </th>
<th></th>
<th>5413 </th>
</tr>
</table>
* Data aggreation