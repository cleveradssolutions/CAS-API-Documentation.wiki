## Authorization

POST [/api/login](https://cleveradssolutions.com/api/login)

```
Request body: multipart/form-data { "email": "examapl@host.com", "password": "thisisapassword" }
```
```
Response JSON:
    {
        "access_token": "Auth token"
    }
```

    Use token for Authorization every API request using the Bearer scheme (Example: 'Bearer $yourToken')
    Token lifetime: 15 minutes.
                            
## Ad Sources

GET [/api/mediation/adsources](https://cleveradssolutions.com/api/mediation/adsources)

```
NO Parameters
Array of objects with structure: { "Id": 'ad source id (integer)', "AdSource_Name": "Ad Source name (string)" }
```
```json
    [
        {
            "Id ": 2,
            "AdSource_Name": "AdMob"
        },
        {
            "Id ": 3,
            "AdSource_Name": "MobFox"
        }
    ]
```
                            
## Applications

GET [/api/mediation/apps](https://cleveradssolutions.com/api/mediation/apps)
```
NO Parameters
Array of objects with structure: { "App_ID": 'app id (integer)', "Bundle_ID": "App Bundle", "Name": "App name", "Status": 
"active/test/inactive" }
```
```
    [
        {
            "App_ID": 999,
            "Bundle_ID": "com.psv.ladybug.color_by_number",
            "Name": "Miraculous Ladybug: Coloring",
            "Status": "active"
        },
        {
            "App_ID": 999,
            "Bundle_ID": "com.hyppo.goodnight",
            "Name": "Good Night Hippo",
            "Status": "active"
        }
    ]
```
                            
## Countries

GET [/api/mediation/country](https://cleveradssolutions.com/api/mediation/country)

```
NO Parameters
Array of objects with structure: { "Id ": 1, "Country_Name": "Algeria" }
```
```json
    [
        {
            "Id ": 4,
            "Country_Name": "Azerbaijan"
        },
        {
            "Id ": 5,
            "Country_Name": "Bangladesh"
        },
        {
            "Id ": 6,
            "Country_Name": "Belgium"
        }
    ]
```
                            
## Mediation report

POST [/api/mediation/data](https://cleveradssolutions.com/api/mediation/data)

```
    Request body: application/json
    {
        "filter": [
            Mandatory filter for report.
            Start/End date for report.
            {
                "type": "date",
                "value": {
                    "beginDate": "YYYY-MM-DD",
                    "endDate": "YYYY-MM-DD"
                }
            }
            Optional filter for report. Available options:
            Report for selected application(s). Separate object for each applications
            {
                "type": "app",
                "value": 0000
            }
            Report for selected country(s). Separate object for each country
            {
                "type": "country",
                "value": "4"
            }
            Report for selected format(s). Separate object for each format. Value = integer id of selected format  (1="Banner" | 2="Interstitial" | 3="Rewarded")
            {
                "type": "format",
                "value": 2
            }
            Report for selected ad source(s). Separate object for each ad source.
            {
                "type": "ad_source",
                "value": "3",
            }
        ],
        "columns": [
            List of columns for report.
            Available column options:
            Ad Source
            {
                "id": "ad_source",
            }
            Application
            {
                "id": "app",
            }
            Date, Week or Month
            {
                "id": "date" | "week" | "month",
            }
            Country
            {
                "id": "country",
            }
            Format
            {
                "id": "format",
            }
            Application platform
            {
                "id": "platform",
            }
            DAU*
            {
                "id": "dau",
            }
            ARPU*
            {
                "id": "arpu",
            }
            Impressions
            {
                "id": "impressions",
            }
            Observed ECPM
            {
                "id": "observed_ecpm",
            }
            Estimated earnings
            {
                "id": "est_earnings",
            }
        ],
        "calcTotal": true | false,
        "currency": "euro" | "usd"
    }

    * - available only without "ad_source" and "format" selection
    
    Example:
	{
	  "filter": [
		{
		  "type": "date",
		  "value": {
			"beginDate": "2021-12-09",
			"endDate": "2021-12-15"
		  }
		},
		{
		  "type": "app",
		  "value": 000
		},
		{
		  "type": "country",
		  "value": 4
		}
	  ],
	  "columns": [
		{
		  "id": "ad_source"
		},
		{
		  "id": "week"
		},
		{
		  "id": "format"
		},
		{
		  "id": "impressions"
		},
		{
		  "id": "observed_ecpm"
		},
		{
		  "id": "est_earnings"
		}
	  ],
	  "calcTotal": true
	}        
```
```
                        
JSON with requesting structure.
{
    "list": [
        {
            "impressions": "219",
            "observed_ecpm": 0.5342465693547845,
            "est_earnings": 0.11699999868869781,
            "week": "2021-0",
            "ad_source": 2,
            "format": 2
        },
        {
            "impressions": "141",
            "observed_ecpm": 0.19148935345893212,
            "est_earnings": 0.026999998837709427,
            "week": "2021-0",
            "ad_source": 2,
            "format": 3
        }
    ],
    "totals": {
        "impressions": "6820",
        "observed_ecpm": 0.31428592090250496,
        "est_earnings": 2.1434299805550836
    }
}
```
                            
## Formats
                            
1: Banner
2: Interstitial
3: Rewarded