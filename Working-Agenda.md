### Review work in 2017
### Data collection
* Sort out [portals](https://github.com/BITS-Research/TracingOpenData/blob/OGD-2020/Data%20collection/OGD2020_%20portals.xlsx)

![Portals List](https://github.com/BITS-Research/TracingOpenData/blob/OGD-2020/Data%20collection/portals.png)

* Build search terms<br>
Use [python](https://github.com/BITS-Research/TracingOpenData/blob/OGD-2020/Data%20collection/search%20terms/searth%20terms.py) to get the portals in full-list.xlsx, and then build [search terms](https://github.com/BITS-Research/TracingOpenData/tree/OGD-2020/Data%20collection/search%20terms) according to different rules and length limits of the three Databases.<br>
* Conduct search(6.27)

### Data cleaning
* Filter Rules: 
1. Language: English;
2. Type: Journal article or Conference paper
3. Time: 2018, 2019, 2020

![Statistics](https://github.com/BITS-Research/TracingOpenData/blob/OGD-2020/Data%20collection/statistics.png)

### Paper download
* Method One：APIs(Failed)
1. Scopus isn’t a full-text database, so I can only get abstract and other basic info by its [API](https://dev.elsevier.com/api_key_settings.html.)
2. Another full-text database ScienceDirect which is also provided by Elsevier doesn’t have all the papers we need. And my application of full-text APIKey hasn’t been approved by Elsevier support center.

* Method Two: Browser Extension(Succeed)
1. There is a [Document Download Manager](https://blog.scopus.com/posts/new-document-download-manager-feature-on-scopus-seamlessly-download-full-text-pdfs) extension which can download full-text of search results by one click, however there’s a limitation of 50 one time, so it still requires lots of time. You can try the Firefox extension, since I contact the support center and they told me the chrome extension doesn’t work.
2. I asked the support center are there any methods to change this limitation and I am waiting for their reply.
3. I also tried to find the source code of this extension but failed, and the [CRX extension]( https://addons.mozilla.org/en-US/firefox/addon/crxviewer/?src=search), which is used to see the source code of Firefox extensions also failed.

### Paper Extraction
* Get readable text
1. Python: Depending on the layout of the PDF, if it is neat, it will be effective, but if it is stange, then it may not work very well.
2. R: Transform PDFs with [OCR](https://cran.r-project.org/web/packages/tesseract/vignettes/intro.html) first and then [analyze](https://uvastatlab.github.io/2019/05/14/reading-pdf-files-into-r-for-text-mining/ )
3. Adobe: Transform the PDFs first and then extract
4. APIs: Lose some papers from Scopus, or we can find a integrated API

* Select extraction objective(such as goal, usage types, and ect.)
* Determine extraction rules
### Data Analysis