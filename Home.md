### Welcome to the ChinaEye FAQ!

#### What is ChinaEye?

ChinaEye is a free/open-source browser extension that allows users to experience the web as if they were living in China. ChinaEye hides all content on blocked sites by doing real-time lookups on a number of proxy sites in China (Beijing, Shenzen, Mongolia, HeilongJiang, Yunnan, etc). If the page is blocked in one or more of these locations, the page appears with content obscured. Similarly, when searching, if a particular search term is censored, then the search results will be obscured as well.

#### How does ChinaEye's search keyword testing work?

ChinaEye marks a search results page as blocked if the search terms match an entry in the keyword list ([here](https://github.com/dhowe/ChinaEye/blob/master/sensitiveKeywords.txt)). The list is based on [a set of censored keywords](https://github.com/jasonqng/chinese-keywords) aggregated by [Jason Q. Ng](http://www.jasonqng.com/) and [latest research results](https://github.com/citizenlab/chat-censorship) from [CitizenLab](https://citizenlab.org/).

#### How does ChinaEye's page testing work?

For pages that are not search result pages, ChinaEye will check the page domain via the http://www.greatfirewallofchina.org/ site, and then mark the page as blocked if all servers fail to reach the domain.

#### What is ChinaEye's Privacy Policy?

ChinaEye does not collect any data about you or your browsing behavior. ChinaEye has no home server and there are no analytic hooks of any kind in the code. ChinaEye stores all of the data required for its operation in your browser's local storage. ChinaEye does not transmit this information to any servers or third parties. For the full privacy policy, see [this page](https://github.com/dhowe/ChinaEye/wiki/Privacy-Policy).



