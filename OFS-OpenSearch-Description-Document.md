## OFS OpenSearch Description Document 

An OpenSearch description document is automatically produced by the Open Federated Search system as defined below.  The OFS system itself hosts this document such that search engines that use OpenSearch can access it on-line at the following URL:

```
http://OFS_hostname:8080/OFS/FedSearch?action=opensearch. 
```

This document is automatically created on demand from the template shown below by inserting a value to each of the placeholders that are indicated by double braces, e.g. {{OFS:adminEmailAddress}}. The first two of these value are user-defined configuration parameters which need to be entered into a SQL table called DB_SEARCH_CONFIG as explained in the installation and configuration instructions. 

{{OFS:system_or_network}} is a name of the private network or system over which this Open Federated Search service is operating.

{{OFS:adminEmailAddress}} is the email point of contact of this Open Federated Search service administrator.

{{OFS:protocol_port_hostname_path}} is that part of the URL for this OFS service which precedes the question mark in a search request, viz: http://OFS_hostname:8080/OFS/FedSearch.  This value is discovered by the OFS system from requests made to it. 



```
<?xml version="1.0" encoding="UTF-8"?>
<OpenSearchDescription xmlns="http://a9.com/-/spec/opensearch/1.1/"
                       xmlns:time="http://a9.com/-/opensearch/extensions/time/1.0/"
                       xmlns:geo="http://a9.com/-/opensearch/extensions/geo/1.0/"
                       xmlns:OFS="http://dstl.gov.uk/OpenFederatedSearch/1.0/">
  <ShortName>Open Federated Search on {{OFS:system_or_network}}</ShortName>
  <Description>Use Open Federated Search to search multiple repositories at once on {{OFS:system_or_network}}</Description>
  <Contact>{{OFS:adminEmailAddress}}</Contact>
  <Url type="application/rss+xml"
       template="{{OFS:protocol_port_hostname_path}?q={searchTerms}&amp;pw={startPage?}&amp;size={count}&amp;exclude={OFS:exludedTerms}&amp;bbox={geo:box}&amp;dtstart={time:start}&amp;dtend={time:end}&amp;norepo={OFS:repoList}&amp;noindex={OFS:noIndexList}&amp;format=rss"/>
       
  <Url type="text/html"
       template="{{OFS:protocol_port_hostname_path}}?q={searchTerms}&amp;pw={startPage?}&amp;size={count}&amp;exclude={OFS:exludedTerms}&amp;bbox={geo:box}&amp;dtstart={time:start}&amp;dtend={time:end}&amp;norepo={OFS:repoList}&amp;noindex={OFS:noIndexList}&amp;format=html"/>
       
  <Url type="application/json" 
       template="{{OFS:protocol_port_hostname_path}}?q={searchTerms}&amp;pw={startPage?}&amp;size={count}&amp;exclude={OFS:exludedTerms}&amp;bbox={geo:box}&amp;dtstart={time:start}&amp;dtend={time:end}&amp;norepo={OFS:repoList}&amp;noindex={OFS:noIndexList}&amp;format=json"/>
      
  <Query role="example" q="management" />
  <Query role="example" q="%22knowledge+management%22" />
  <Language>en-uk</Language>
  <OutputEncoding>UTF-8</OutputEncoding>
  <InputEncoding>UTF-8</InputEncoding>
</OpenSearchDescription>
```

The parameters in the above template that are shown with single braces, e.g. {searchTerms}, are returned "as-is" by the OFS system, i.e. without substitution. The meaning of each of these terms is provided in the specification that defines the respective xml namespace, viz:

For the default namespace:   [OpenSearch Version 1.1](http://www.opensearch.org/Specifications/OpenSearch/1.1) 

For the "time" namespace:  [OpenSearch Time Extension Version 1.0](http://www.opensearch.org/Specifications/OpenSearch/Extensions/Time/1.0/Draft_1)

For the "geo" namespace: [OpenSearch Geo Extensikon Version 1.0](http://www.opensearch.org/Specifications/OpenSearch/Extensions/Geo/1.0/Draft_1)

For the "OFS" namespace:  --- this document.

For convenience, the meaning of all the relevant terms from the cited specifications is shown below.

    pw={startPage}  where startPage is an integer  (starting at 1 for first page)
    
    size={count}    where count is an integer number of hits per page (per search engine) 
    
    exclude={OFS:exludedTerms} where {OFS:excludedTerms} is a URL encoded list of space      				separated terms. Use double quotes (%22) around exact phrase matches. NB the exclusion of terms is applied to the snippets of matching text, not the whole document, and so must appear in the same field as the matching 			   text, normally in the same sentence.
    	
    bbox={geo:box}  where {geo:box} is a comma separated list of numbers: minLon, minLat, maxLon, maxLat forming a bounding box.
            
    dtstart={time:start} applies a time filter to the field "dcterms:valid" in form 
                    2017-10-23 or 2017-10-23T12:02:34 
                    
    dtend={time:end} applies a time filter to the field "dcterms:valid" in form 
                    2017-10-23 or 2017-10-23T12:02:34
                    NB Do not use dtstart or dtend if the repository being search does not 
                    have a date field associated with each document.                  
         	
    norepo={OFS:repoList} Exclude searching of named repositories, where {repoList} is a comma separated list of repo names.
         
    noindex={OFS: indexList} Exclude searching of specific indexes on specific repository 				  name, where {indexList} is slash separated list of indexes to ignore on the specified repository name, comma separated between repo names, e.g. &noindex=repo1/index1/index2,repo2/index3/index4 
    
    format=rss, json or html.