# Bahamian Political Party Affiliation Network

An interactive network of Bahamian political parties and candidates from 1997-2026

This project uses Bahamian election data from 1997-2026 to create an interactive bipartite network. This is a bipartite network as its nodes are two separate entities: political parties and candidates. A link exists between two nodes types only if they were affiliated with a party while running for a constituency in an election from 1997-2026. 

While independents are not members of a political party, instead of excluding them I associated independents with a single "IND" node representing non-affiliation. Further, for those not familiar with Bahamian politics, the Coalition of Independents (COI) is a political party in its own right — I know — and is coded separately from independents. You can find all of the parties currently represented in the data from 1997-2026 below.

## Political Parties in the Network

| Code | Party Name | Elections Contested | Candidates |
| ---- | ---------- | --------------------| ---------- |
| FNM | Free National Movement | 1997–2026 | 163 |
| PLP | Progressive Liberal Party | 1997–2026 | 147 |
| IND | Independent (Not a Party) | 1997–2026 | 99 |
| DNA | Democratic National Alliance | 2012-2021 | 85 |
| COI | Coalition of Independents | 2021, 2026 | 63 |
| C+L | Coalition + Labour | 2002 | 28 |
| BDM | Bahamas Democratic Movement | 2002, 2007 | 24 |
| BCP | Bahamas Constitution Party | 2002, 2012, 2017 | 21 |
| UC | United Coalition | 2021 | 21 |
| GCP | Grand Commonwealth Party | 2021 | 21 |
| BNCP | Bahamas National Coalition Party | 2017 | 15 |
| KGM | Kingdom Government Movement | 2021 | 14 |
| BFA | Bahamas Freedom Alliance | 1997 | 8 |
| SUR | Our Survivors Party (OSPP) | 1997, 2002 | 4 |
| RGM | Righteous Government Movement | 2021 | 5 |
| TPM | The People's Movement | 2017 | 5 |
| FTMMP | Faith that Moves Mountains Party | 2021 | 2 |
| BWFM | Bahamian Way Forward Movement | 2021 | 2 |

## Interacting with this Repository 

The main course is the interactive visualization, if you were a candidate in an election during the time period, look and see if you can find yourself. If you have a friend or relative, try and do the same. There is also a notebook that walks you through code and analyzes the network. An interesting story is the trajectory of Halston Moultrie who was affiliated with a number of parties throughout his political career. In the data, Halston Moultrie starts with the Bahamas Freedom Alliance in 1997, then runs for the Coalition + Labour alliance in 2002, wins Nassau Village for the Free National Movement in 2017, and finally runs under the United Coalition in 2021. He is one of our 82 "switchers" in the data set that we explore in an analysis. So, you can either interact with the visualization or follow along with the analysis.

## Motivation

I took two network science courses this semester (Fall 2026) and I'm a hammer looking for nails (networks) everywhere. Horrible jokes aside, I've not encountered much Caribbean-related network data and so a part of my Christmas break is figuring out how I can make network data from 'scratch' and analyze it. I also think networks are very cool things to look at. Let's see where this goes.

## Data Sources & Limitations

You might be wondering where are other parties such as the Bahamian Democratic Party (BDP), the United Bahamian Party (UBP) (if you look hard enough, you'll find them), the Social Democratic Party, and many others. Unfortunately, all of the data sources are from the internet and I could only find data as early as 1997. Of course, we have election results dating back earlier than that; however, to expand the timeframe requires disaggregated information about every candidate in every constituency which I currently do not have. Whenever I can get my hands on more data beyond this timeframe I will update the network.

I'm sure that everything here is not correct, I'm limited to online sources and other secondary information that provides some context. For instance, a common issue I ran into was that some records often listed certain candidates as "Independent" while they would consider themselves to be affiliated with a party. If you see any mistakes please email me at taytemadderley@gmail.com and I will fix it. 
