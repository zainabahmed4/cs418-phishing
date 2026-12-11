# Phishing Websites Shared Some of the Same Features as Legitimate Sites

In order to trick people into sharing sensitive information, such as passwords, phishing websites imitate legitimate ones. We researched two collections of website data to see which features are shared between phishing and legitimate websites. We specifically looked at connection security, web addresses, and password fields in order to see if these features were reliable in distinguishing between the two.

In the collected data, we analyzed how often legitimate and phishing sites obtained the highest rating for connection security. This means it looked at how a site protected information when it traveled between the user’s site and browser. In the UCI Phishing dataset, 701 of 4,898, or 14% of phishing records and 5,630 of 6,157, or 91% of legitimate records obtained that rating. Across all three web address length groups, legitimate sites received it the most often. However, about 1 in 7 phishing records obtained the same ratings in general, so it was not consistent evidence of legitimacy by itself.

![Some phishing sites received the highest connection-security rating in every address-length group](figures/uci327-ssl-by-url-length.png)

*Figure 1. Legitimate sites received the highest rating more often in all three address-length groups.*

Web addresses told a different (but equally incomplete) story. In the larger PhiUSIIL dataset, the median special-character ratio, which is the share of URL characters counted as special symbols,  was 8.0% for phishing addresses and 4.2% for legitimate ones. Since phishing addresses also tended to be longer, we compared short, medium, and long URLs separately. Among medium-length URLs (26–40 characters), the medians were 7.7% and 3.6%. The difference remained, but the groups overlapped. This showed that punctuation alone could not reliably identify a scam.

![Phishing addresses typically contained a larger share of special characters at similar lengths](figures/phiusiil-special-character-ratio.png)

*Figure 2. The difference was smallest among the shortest addresses.*

Password fields showed how much the comparison depended on which pages we looked at. Across the larger collection, about 5% of phishing pages and 14% of legitimate pages contained a password field. Among pages with 101 to 500 lines of webpage code, the pattern was reversed. About 17% of phishing pages had a password field, compared with about 4% of legitimate pages.

![Password fields were more common on phishing pages in the 101–500-line group](figures/password-fields-by-webpage-size.png)

*Figure 3. Password fields were less common on phishing pages overall, but more common in the 101–500-line group.*

Our findings showed similarities existed between phishing and legitimate websites, but we could not conclude which features fooled users. However, the overlap suggested that users should not rely on only single features to make conclusions, rather a combination of features.