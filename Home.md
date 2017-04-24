### Welcome to the ChinaEye FAQ!

#### What is ChinaEye?

ChinaEye is a free/open-source browser extension that allows users to experience the web as if they were living in China. ChinaEye hides all content on blocked sites by doing real-time lookups on a number of proxy sites in China (Beijing, Shenzen, Mongolia, HeilongJiang, Yunnan, etc). If the page is blocked in one or more of these locations, the page appears with content obscured. Similarly, when searching, if a particular search term is censored, then the search results will be obscured as well.

#### How does ChinaEye's search keyword testing work?

ChinaEye marks a search results page as blocked if the search terms match an entry ([here](https://github.com/jasonqng/chinese-keywords/blob/master/csv/no-dummy-vars-for-categories-and-themes_only-sensitive-words.csv)). This [list](https://citizenlab.org/2014/12/repository-censored-sensitive-chinese-keywords-13-lists-9054-terms/), maintained by [Jason Q. Ng](http://www.jasonqng.com/) of [CitizenLab](https://citizenlab.org/), aggregates 13 existing online lists of blocked or censored terms.

#### How does ChinaEye's page testing work?

For pages that are not search result pages, ChinaEye will check the page domain via the http://www.greatfirewallofchina.org/ site, and then mark the page as blocked if all servers fail to reach the domain.