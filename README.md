**[Read the one-page summary of this project](PUBLIC-REPORT.md)**

## Main Findings (Narrative Analysis)

- In the UCI Phishing Websites dataset, 14.31% of phishing sites and 91.44% of legitimate sites fell into SSL category `1`.
- In the UCI Phishing Websites dataset, 16.54% of phishing sites and 52.95% of legitimate sites had subdomain characteristics categorized as legitimate-looking.  
- In the PhiUSIIL dataset, phishing URLs had a median special-character ratio of 0.080 compared with 0.042 for legitimate URLs, and the difference remained when URLs were compared within similar length groups.
- In the PhiUSIIL dataset, password fields were more common on legitimate pages overall (13.85% vs. 5.39%), but among pages with 101 to 500 lines of code, they were more common on phishing pages (17.16% vs 3.78%).

### Some phishing sites share the SSL category common among legitimate sites

We compared the share of sites in SSL category `1` within each website label. In this dataset, 701 of 4,898 phishing sites (14.31%) and 5,630 of 6,157 legitimate sites (91.44%) fell into that category. To check whether differences in URL length could explain the overall gap, we repeated the comparison within each of the three URL-length categories. The gap persisted in every category, with rates ranging from 12.36% to 16.87% for phishing sites and from 90.60% to 100% for legitimate sites. The 100% rate came from a group of only 52 legitimate sites, so it should be interpreted with caution. SSL category `1` was much more common among legitimate sites, yet some phishing sites shared it across all three URL-length categories.

![Share of phishing and legitimate sites in SSL category 1, overall and by URL-length category](figures/uci327-ssl-by-url-length.png)

### Legitimate-looking subdomains appear in both groups, but more often among legitimate sites

I found that 810 of 4,898 phishing sites (16.54%) and 3,260 of 6,157 legitimate sites (52.95%) were in the legitimate-looking subdomain category. I checked the same comparison within each of the dataset's three URL-length categories, and the pattern held in all of them: the phishing shares ranged from 10.84% to 16.72%, while the legitimate shares ranged from 48.08% to 53.47%. This sugests that a legitimate-looking subdomain is shared by both groups, but it's much more common among legitimate sites in this sample. URL length does not explain away the overall pattern, although the `URL_Length = 0` subgroup is small, with 83 phishing and 52 legitimate sites, so its 95% confidence intervals are wider and that subgroup estimate is less precise. These are publisher-defined categories rather than raw subdomain counts, which limits how specifically I can interpret the underlying URL structure.

![Share of phishing and legitimate sites with legitimate-looking subdomain characteristics, overall and by URL-length category](figures/subdomain_comparison.png)


### Phishing URLs have higher special-character ratios within URL-length groups

In the PhiUSIIL dataset, phishing URLs had a median special-character ratio of 0.080 compared with 0.042 for legitimate URLs. One possible explanation was that phishing URLs also tend to be longer, so we repeated the comparison within similar URL-length groups. The difference was small among short URLs, with medians of 0.050 for phishing and 0.045 for legitimate URLs, but became larger among medium URLs (0.077 vs. 0.036) and long URLs (0.101 vs. 0.024). The 95% bootstrap confidence intervals were extremely narrow for most groups because of the large sample sizes; for the long phishing group, the interval was approximately 0.100 to 0.102. This suggests that URL length alone does not explain the higher special-character ratios among phishing URLs. However, the long-URL comparison should be interpreted cautiously because it has 36,066 phishing URLs but only 798 legitimate URLs. The groups also overlap, so special-character ratio by itself can't determine whether a URL is phishing.

![Median special-character ratio for phishing and legitimate URLs overall and within URL-length groups](figures/phiusiil-special-character-ratio.png)

[See the analysis code in narrative.ipynb](notebooks/narrative.ipynb)

### Password fields are more common on phishing pages within similar webpage-size groups

In the PhiUSIIL dataset, password fields appeared on 13.85% of legitimate pages compared with 5.39% of phishing pages. One possible explanation was that legitimate pages generally had more recorded lines of code, so we repeated the comparison within webpage-size groups. Among pages with 101 to 500 lines, the pattern reversed: 17.16% of phishing pages had password fields compared with 3.78% of legitimate pages. The 95% Wilson confidence intervals were 16.67–17.66% for phishing pages and 3.55–4.03% for legitimate pages. These narrow intervals suggest that the percentages are estimated precisely within this sample. Phishing pages also had higher rates in the 501 to 2,000 and 2,001 to 10,000 groups. This direction remained when we restricted the analysis to HTTPS pages and when we kept one row per URL. These results show that both classes share password fields, but their relationship with classification differs depending on webpage size. However, line count is not the best measure of webpage size, and the confidence intervals assume independent observations without accounting for collection bias. We excluded pages with 100 lines or fewer because there were no legitimate examples, and pages above 10,000 lines because there were only four phishing examples. These associations do not establish what causes the pattern or whether password fields fool people.

![Password fields are more common on phishing pages within similar webpage-size groups](figures/password-fields-by-webpage-size.png)

[See the analysis code in narrative_password_fields.ipynb](notebooks/narrative_password_fields.ipynb)


# CS 418 Research Project

### Which URL and webpage features are shared by both phishing and legitimate websites, potentially making them harder to distinguish?


## Data documentation

See [DATASHEET.md](DATASHEET.md) for our codebooks, reproduction steps, and access and reuse details.

| Role | Dataset | Original source | License or terms |
|---|---|---|---|
| Primary | PhiUSIIL Phishing URL (UCI 967) | [UCI 967](https://archive.ics.uci.edu/dataset/967/phiusiil+phishing+url+dataset) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Primary | Phishing Websites (UCI 327) | [UCI 327](https://archive.ics.uci.edu/dataset/327/phishing) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Secondary | Website Phishing (UCI 379) | [UCI 379](https://archive.ics.uci.edu/dataset/379/website+phishing) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Secondary | Tranco Top Sites | [Tranco](https://tranco-list.eu/), [snapshot Y8YJG](https://tranco-list.eu/list/Y8YJG) | Majestic: CC BY 3.0<br>Chrome User Experience Report (CrUX): CC BY-SA 4.0<br>Cloudflare Radar: CC BY-NC 4.0<br><br>Upstream licenses; combined Tranco redistribution terms unverified. |

For the UCI datasets, reuse requires credit to the original creators, links to the source and license, and a description of any changes. PhishTank is an original collection source for the phishing datasets, not a separate dataset loaded by our notebooks.

Our data covers selected website samples and URL/webpage features, not how people respond to phishing. We can compare patterns in these samples, but we cannot say which features cause people to fall for phishing or assume the results apply to all websites.

## Dataset Notes:

### Primary Dataset #1:

**Source** UCI Machine Learning Repository
https://archive.ics.uci.edu/dataset/967/phiusiil+phishing+url+dataset

This dataset contains URL and webpage characteristics for legitimate and phishing websites. We will use it as our main dataset to examine which URL, domain, security, and webpage features are associated with phishing.

- **Rows:** 235795
- **Columns:** 56
- **What one row represents:** Each row is a URL and it's corresponding webpage. Whether that's a legitimate URL or a phising URL.
- **Feature types:** Primarily numerical and binary features, with some categorical/text fields. Features cover URL structure, domain information, character patterns, security properties, and webpage characteristics.
- **Missing values:** None
- **Columns of interest:** `URLLength`, `DomainLength`, `IsDomainIP`, `NoOfSubDomain`, `HasObfuscation`, `ObfuscationRatio`, `DegitRatioInURL`, `SpacialCharRatioInURL`, `IsHTTPS`, `URLSimilarityIndex`, `TLDLegitimateProb`, `DomainTitleMatchScore`, `URLTitleMatchScore`, `HasFavicon`, `HasCopyrightInfo`, `HasSocialNet`, `HasPasswordField`, `HasSubmitButton`, and `label`
- **Class counts:** Label = 1 means legitimate URL and label = 0 means phishing URL
- **Data source/coverage:** Legitimate URLs were collected from the Open PageRank Initiative, while phishing URLs were collected from PhishTank, OpenPhish, and MalwareWorld.
- **Time coverage:** UCI only says that most URLs used to construct the dataset were recent/latest URLs at the time, and lists the dataset as created in 2024.
- **Geographic coverage:** Not specified. There is no location/country variable in UCI's listed features either. And no context is provided in the research paper either. 

### Primary Dataset #2: Phishing Websites

**Source:** UCI Machine Learning Repository  
https://archive.ics.uci.edu/dataset/327/phishing

This dataset contains website characteristics that can be used to distinguish phishing websites from legitimate websites. We will use it as a comparison dataset to examine which URL, domain, redirect, security, and webpage features are associated with phishing.

- **Rows:** 11,055
- **Columns:** 31 total (30 features and 1 target column, `Result`)
- **What one row represents:** One webpage represented by 30 extracted phishing-related features and its classification result
- **Feature types:** The source dataset encodes the features as integers, primarily using values such as -1, 0, and 1. When the ARFF file was initially loaded, the values were read as strings, so they were converted to integers in the notebook.
- **Missing values:** None.
- **Columns of interest:** `having_IP_Address`, `URL_Length`, `Shortining_Service`, `having_At_Symbol`, `Prefix_Suffix`, `having_Sub_Domain`, `SSLfinal_State`, `Redirect`, `age_of_domain`, `Google_Index`, and `Result`
- **Class counts:** `Result = -1` has 4,898 rows and `Result = 1` has 6,157 rows
- **Data source/coverage:** The dataset was collected mainly from the PhishTank archive, MillerSmiles archive, and Google search operators
- **Time coverage:** Exact collection dates are not documented by UCI. The dataset was donated on March 25, 2015; the introductory paper was published in 2012
- **Geographic coverage:** No specific geographic area is given; the dataset consists of websites collected from online sources rather than observations from a particular city or country

### Secondary Dataset #1: Website Phishing

**Source:** UCI Machine Learning Repository  
https://archive.ics.uci.edu/dataset/379/website+phishing

This dataset will be compared against our primary phishing datasets to examine whether URL, domain, traffic, and webpage-related features show similar patterns across different phishing datasets.

- **Rows:** 1,353
- **Columns:** 10 total (9 features and 1 target column, `Result`)
- **What one row represents:** One website represented by phishing-related features and its classification result
- **Feature types:** The source dataset encodes the features as integers using values such as -1, 0, and 1. When the ARFF file was initially loaded, the values were read as strings.
- **Missing values:** None
- **Columns of interest:** `URL_Length`, `having_IP_Address`, `SSLfinal_State`, `age_of_domain`, `web_traffic`, `Request_URL`, `URL_of_Anchor`, and `Result`
- **Class counts:** `Result = -1` has 702 phishing websites, `Result = 0` has 103 suspicious websites, and `Result = 1` has 548 legitimate websites
- **Data source/coverage:** The phishing websites were collected from the PhishTank archive, while legitimate websites were collected from Yahoo and Starting Point directories.
- **Time coverage:** A specific observation-level time span is not provided by UCI. The associated research paper was published in 2014, and the dataset was donated to UCI in 2016.
- **Geographic coverage:** No specific geographic area is given; the dataset consists of websites collected from online sources rather than observations from a particular city or country.

### Secondary Dataset #2: Tranco Top Sites

**Source:** Tranco

[https://tranco-list.eu/](https://tranco-list.eu/)

This dataset ranks popular website domains. We will use it as a comparison dataset to see how the structure of popular domains differs from phishing URLs.

- **Rows:** 1,000,000
- **Columns:** 2 original columns and 6 total after adding 4 domain structure features
- **What one row represents:** One domain and its popularity rank in the Tranco snapshot
- **Feature types:** `rank` and the two count features are integers, `domain` is a string, and the hyphen and number features are booleans
- **Missing values:** None. There are also no duplicate domains.
- **Columns of interest:** `rank`, `domain`, `domain_length`, `number_of_dots`, `contains_hyphen`, and `contains_number`
- **Data source/coverage:** The standard Tranco list contains pay-level domains rather than full URLs or subdomains
- **Time coverage:** The Y8YJG snapshot was generated on September 26, 2026, using rankings from August 28 to September 26, 2026. We downloaded it on September 27, 2026.
- **Geographic coverage:** The domains are not limited to a specific country. The dataset does not include a country column, so geographic representation cannot be measured directly.

We plan to compare these popular domains with domains from PhiUSIIL. Our current notebooks prepare the Tranco features but do not run this comparison yet. This will help us see whether features such as domain length, dot count, hyphens, and numbers differ between popular and phishing domains.

## Exploratory Analysis

For this checkpoint, we explored the datasets to get a better idea of what the features look like and how they relate to phishing classification. Most of our analysis focused on the PhiUSIIL dataset, the Website Phishing dataset, and the Phishing Website dataset.

### Revised Research Question

Our original question was:

**Which features of phishing links and webpages make them harder for people to recognize?**

After looking more closely at the data, we realized that the datasets do not actually measure whether a person was fooled by a phishing website. Because of that, we revised our question to:

**Which URL and webpage features are shared by both phishing and legitimate websites, potentially making them harder to distinguish?**

### Anomalies We Found

| Dataset | Anomaly | Rows affected | What we did |
|---|---|---:|---|
| PhiUSIIL | Repeated URLs | 850 rows across 425 URLs | Kept and flagged because the rows were not exact duplicates and had matching labels |
| PhiUSIIL | Stored URL length did not match the URL text | 187,151 | Kept and flagged because most differences were only one character |
| PhiUSIIL | HTTPS feature did not match the URL scheme | 493 | Kept and flagged for further review |
| PhiUSIIL | Very long URLs | 2,350 above the 99th percentile | Kept because long URLs can still be valid |
| Website Phishing | Duplicate feature/classification combinations | 629 | Kept because the dataset does not include unique website IDs, so we cannot confirm they are duplicate websites |
| Website Phishing | Columns originally loaded as strings | 1,353 | Converted the encoded feature values to integers |
| Both datasets | Missing values | 0 | No action needed |
| Phishing Websites (UCI 327) | Extra repeated feature/classification rows found in the final check | 5,206 | Kept because there are no website IDs to confirm duplicate websites |

### Main Findings

A few patterns stood out during the exploratory analysis:

- Phishing URLs in PhiUSIIL were generally longer than legitimate URLs. The median phishing URL length was 34 characters compared with 26 for legitimate URLs.
- Phishing URLs also tended to have a higher special-character ratio. This difference was still visible after splitting URLs into short, medium, and long groups.
- The IP address feature had a higher phishing rate in PhiUSIIL and the Website Phishing secondary dataset. However, IP-based domains were very rare in PhiUSIIL, so this feature would not identify most phishing websites by itself.
- HTTPS was common among legitimate websites, but almost half of the phishing rows in PhiUSIIL also used HTTPS. This shows that HTTPS alone is not enough to decide whether a website is legitimate.
- The two datasets showed some similar patterns, but they do not always measure features in exactly the same way, so the results should be compared carefully.
- In the Phishing Websites primary dataset, 736 phishing websites had URL lengths categorized as legitimate. This shows that phishing websites don't necessarily have suspicious-looking URL lengths.
- When looking at subdomains, 810 phishing websites had subdomain characteristics categorized as legitimate. This suggests that some phishing websites have normal-looking domain structures.
- SSL characteristics also stood out, with 701 phishing websites having SSL characteristics categorized as legitimate. This shows that phishing websites can still have security-related characteristics typically associated with legitimate websites.
- When comparing SSL characteristics between the Phishing Websites primary and Website Phishing secondary datasets, the legitimate-associated category (1) was the most common in both, accounting for 57.27% and 55.51% of websites, respectively. However, these percentages include both phishing and legitimate websites.

Overall, the EDA suggests that combinations of URL and webpage features may be more useful than relying on one feature by itself. Our next steps are to continue comparing features across datasets and focus on patterns that appear consistently.



Group members: Srijani Prekki, Catherine Carter, Zainab Ahmed, Mehtab Kaur
