[Homedepot](https://apify.com/jupri/homedepot?fpr=data)

# Welcome to Home Depot Browser

![](https://apify.com/actor-badge?actor=jupri~homedepot&ts=0)

![dont be sad readme is here](https://images.apifyusercontent.com/dnwgA8DF0Cb90q8FRY3JN3pV9GcfxX5z_IaY8PUb1YI/w:1800/cb:1/aHR0cHM6Ly9yYXcuZ2l0aHVidXNlcmNvbnRlbnQuY29tL0p1cHJpR0gvcmVzb3VyY2VzL21haW4vY2F0cy9jYXRmcmFtZS5wbmc.webp)

## About Homedepot.com

**The Home Depot, Inc.**, is an American [multinational](https://en.wikipedia.org/wiki/Multinational_corporation) [home improvement](https://en.wikipedia.org/wiki/Home_improvement) retail corporation that sells [tools](https://en.wikipedia.org/wiki/Tool), [construction](https://en.wikipedia.org/wiki/Construction) products, appliances, and services. Home Depot is the largest home improvement retailer in the United States.[[3]](https://en.wikipedia.org/wiki/The_Home_Depot#cite_note-3) In 2021, the company had 490,600 employees and more than $151 billion in revenue. The company is headquartered in incorporated [Cobb County, Georgia](https://en.wikipedia.org/wiki/Cobb_County,_Georgia), with an [Atlanta](https://en.wikipedia.org/wiki/Atlanta) mailing address.[[4]](https://en.wikipedia.org/wiki/The_Home_Depot#cite_note-4)

![enter image description here](https://images.apifyusercontent.com/d31hHsOTGy_5zklm8zLt6WFks9M0_oV8nuZR9mJZ4ps/w:1800/cb:1/aHR0cHM6Ly91cGxvYWQud2lraW1lZGlhLm9yZy93aWtpcGVkaWEvY29tbW9ucy9kL2RkL0hvbWVfRGVwb3RfYWVyaWFsLmpwZw.webp)

## 🛒 About This Actor

Scrape Homedepot.com for Product Info, Reviews, Questions & Answers, etc.

![enter image description here](https://images.apifyusercontent.com/5GjgR2wChxMJT9IZHzl1Xhh-DsnuwqqcNPKoMZpwqC8/w:1800/cb:1/aHR0cHM6Ly9pbWFnZS5zaHV0dGVyc3RvY2suY29tL2ltYWdlLXZlY3Rvci92ZWN0b3ItaWxsdXN0cmF0aW9uLXVuZGVyLWNvbnN0cnVjdGlvbi1zaWduLTI2MG53LTE2NjUwODQyNTAuanBn.webp)

## 🛒 Disclaimer

- 👉 *Free Trial limited to maximum **5** queries*
- 👉 *Free Trial limited to first **100** results*
- 👉 *Maximum number of results for Product Search is **786***
- 👉  ***US** (United States) Proxy is required*

## 🛒 Tutorial

### 🧺 Parameters

| Name | Type | Description |
| --- | --- | --- |
| `query` | ***string array*** | List of Query, or Search Terms or Start URL |
| `limit` | ***integer*** | Number of results (per-query) |

### 🧺 Basic Usage

Searching product

```
{ "query": ["cat litter"], "limit": 40 }
```

### 🧺 Advanced Usage

#### HomeDepot Query Language (`HDQL`)

```
[ <COMMAND:> | # | @ ] [ <NAME> | <ID> | <KEYWORD> | <URL> ] [ /<SECTION> ]
```

#### Possible `QUERY`  values

| Format | Example | Description |
| --- | --- | --- |
| **<*KEYWORDS*>** | `search terms` | ***Search Anything*** |
| `stores:<KEYWORDS>` | `stores:washington` | Search for stores |
| **<*NAVIGATION_ID*>** | `N-5yc1vZcgy4` | ***Browse Category*** |
| **<*PRODUCT_ID*>** | `312406434` | ***Product Data*** |
| `/info` | `312406434/info` | Product info |
| `/reviews` | `312406434/reviews` | Product reviews |
| `/images` | `312406434/photos` | User submitted images |
| `/questions` | `312406434/questions` | Questions & answers |
| **store:<*STORE_ID*>** | `store:2406` | **Store Data** |
| `/info` | `store:2406/info` | Store info |
| `/content` | `store:2406/content` | Store content |
| `/services` | `store:2406/services` | Store services |
| `/reviews` | `store:2406/reviews` | Store reviews |
| **collection:<*NAME*>** | `collection:id-41002` | **Collection Data** |
| `/info` | `collection:id-41002/info` | Collection info |
| `/products` | `collection:id-41002/products` | Collection products |
| **https:<*URL*>** | `https://www.homedepot.com` | ***Start URL*** |
|  | `https://www.homedepot.com/s/...` | Search page |
|  | `https://www.homedepot.com/p/...` | Product page |
|  | `https://www.homedepot.com/b/...` | Category page |
|  | `https://www.homedepot.com/l/...` | Store page |
|  | `https://www.homedepot.com/collection/...` | Collection page |
|  | `https://www.homedepot.com/room/...` | Shop By Room |

## 🛒 Support

⚡️ Feel free to [reach out](https://console.apify.com/actors/dGvcjskBBjOux4Iw9/issues) to the developer for any issues or suggestions for improvement.

![](https://images.apifyusercontent.com/o_-neKI6WLhgkP-7mZJvwUt9r0nRB4R6iF3cyty6t8Q/w:1800/cb:1/aHR0cHM6Ly9hcGlmeS11cGxvYWRzLXByb2QuczMudXMtZWFzdC0xLmFtYXpvbmF3cy5jb20vNVN4Wmh3WXdwa25GazhlazktY2F0LmdpZg.webp)