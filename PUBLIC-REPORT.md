# Phishing sites shared familiar features with legitimate websites

A familiar-looking web address or a password box can make a page feel routine, even when the page was set up to steal account details. We compared two collections of phishing and legitimate websites to see which features the two groups shared and when those features were more common in one group.

In the UCI Phishing Websites collection, we looked at the part before the main site name, such as “shop” in “shop.example.com.” The dataset’s rules rated that part of the address as legitimate-looking for 810 of 4,898 phishing records, about one in six, and 3,260 of 6,157 legitimate records, just over half. That overlap meant a familiar address pattern alone was an unreliable clue in this sample.

In the larger PhiUSIIL collection, we ranked addresses by the share of characters that were symbols, such as slashes and hyphens. Symbols made up 8% of the middle phishing address and 4.2% of the middle legitimate address. The table shows that the gap was small among short addresses and widest among long ones. The long-address comparison included only 798 legitimate examples and more than 36,000 phishing examples.

*The gap in symbol use was widest among long web addresses.*

| Address length | Phishing addresses | Legitimate addresses |
| --- | ---: | ---: |
| Short | 5.0% | 4.5% |
| Medium | 7.7% | 3.6% |
| Long | 10.1% | 2.4% |

*Values show the middle share of characters that were symbols in each group.*

Password boxes also appeared in both groups. Across PhiUSIIL, about 14% of legitimate pages and 5% of phishing pages had one. The chart shows how the pattern flipped among pages with 101 to 500 lines of code, a rough measure of page size. In that group, roughly one in six phishing pages had a password box, compared with one in 26 legitimate pages.

![Password boxes appeared more often on legitimate pages overall, but more often on phishing pages among pages with 101 to 500 lines of code.](figures/report-password-boxes.svg)

For someone deciding whether to enter a password, the overlap mattered because the same familiar feature appeared on both kinds of sites. The collections recorded what appeared on pages and in their addresses. They offered no evidence about which features actually persuaded visitors to enter their information.
