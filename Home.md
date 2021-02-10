# Svenska herrgårdars API

Svenska herrgårdar har ett RESTfull API för att att konsumera data från Svenska herrgårdars databas. 

API:et returnerar ett json-respons. Responsen speglar relationerna i databasen. T ex tillhör gården en socken, vilken i sin tur tillhör ett härad och som då slutligen tillhör ett landskap.

För att få med gårdens ägarlängd kan man lägga till `with=post`. T ex `http://svenskaherrgardar.se/api/v1/gard?with=post`. För att begränsa datamängden kan man lägga till attributen `offset` och `limit`.

Exempel
`http://svenskaherrgardar.se/api/v1/gard?with=post&offset=100&limit=100`.

## Alla gårdar

> GET http://svenskaherrgardar.se/api/v1/gard

```
[
    {
        "id": 1,
        "toraid": "23372",
        "namn": "Agdatorp",
        "socken": {
            "namn": "Nättraby",
            "harad": {
                "namn": "Medelstad",
                "landskap": {
                    "namn": "Blekinge"
                }
            }
        }
    },
    {
        "id": 2,
        "toraid": "23373",
        "namn": "Allatorp",
        "socken": {
            "namn": "Nättraby",
            "harad": {
                "namn": "Medelstad",
                "landskap": {
                    "namn": "Blekinge"
                }
            }
        }
    },
```

## En gård med id

> GET http://svenskaherrgardar.se/api/v1/gard/2

```
[
    {
        "id": 2,
        "toraid": "23373",
        "namn": "Allatorp",
        "socken": {
            "namn": "Nättraby",
            "harad": {
                "namn": "Medelstad",
                "landskap": {
                    "namn": "Blekinge"
                }
            }
        }
    }
]
```

## Flera gårdar med specifika id

> GET http://svenskaherrgardar.se/api/v1/gard?id=3,4,67

```
[
    {
        "id": 3,
        "toraid": 1234l,
        "namn": "Alnaryd",
        "socken": {
            "namn": "Tving",
            "harad": {
                "namn": "Medelstad",
                "landskap": {
                    "namn": "Blekinge"
                }
            }
        }
    },
    {
        "id": 4,
        "toraid": null,
        "namn": "Angelskog",
        "socken": {
            "namn": "Ronneby",
            "harad": {
                "namn": "Medelstad",
                "landskap": {
                    "namn": "Blekinge"
                }
            }
        }
    },
    {
        "id": 67,
        "toraid": null,
        "namn": "Möllegården",
        "socken": {
            "namn": "Fridlevstad",
            "harad": {
                "namn": "Medelstad",
                "landskap": {
                    "namn": "Blekinge"
                }
            }
        }
    }
]
```

## En gård med TORAid

> GET http://svenskaherrgardar.se/api/v1/gard?toraid=23598

```
[
    {
        "id": 2,
        "toraid": "23373",
        "namn": "Allatorp",
        "socken": {
            "namn": "Nättraby",
            "harad": {
                "namn": "Medelstad",
                "landskap": {
                    "namn": "Blekinge"
                }
            }
        }
    }
]
```

## Flera gårdar med TORAid

> GET http://svenskaherrgardar.se/api/v1/gard?toraid=23598,24472

```
[
    {
        "id": 2,
        "toraid": "23373",
        "namn": "Allatorp",
        "socken": {
            "namn": "Nättraby",
            "harad": {
                "namn": "Medelstad",
                "landskap": {
                    "namn": "Blekinge"
                }
            }
        }
    },
    {
        "id": 6,
        "toraid": "23374",
        "namn": "Augerum",
        "socken": {
            "namn": "Augerum",
            "harad": {
                "namn": "Östra",
                "landskap": {
                    "namn": "Blekinge"
                }
            }
        }
    }
]
```

## Flera gårdar med sina poster (ägarlängd) med specifika id

> GET http://svenskaherrgardar.se/api/v1/gard?id=24,25&with=post

```
[
    {
        "id": 24,
        "toraid": null,
        "namn": "Gammalstorp",
        "poster": [
            {
                "ar_borjan": 1945,
                "ar_slut": null,
                "ar_anm": "Omkring",
                "ag_arr": "Ägare",
                "typ": null,
                "storlek_herrgard_mtl": null,
                "storlek_har": "4.00",
                "storlek_aker_har": null,
                "gods_mantal": null,
                "gods_hektar": "4.00",
                "gods_aker_hektar": null,
                "taxering": 24000,
                "brukareforhallande": null,
                "kommentar": null,
                "jordnatur": [
                    {
                        "namn": "kyrkoherdeboställe"
                    },
                    {
                        "namn": "kyrko"
                    }
                ],
                "agare_person": {
                    "namn": "Gammalstorp och Ysane pastorat",
                    "efternamn": null,
                    "titel_tjanst": null,
                    "titel_familj": null
                },
                "maka1_person": null,
                "maka2_person": null,
                "status": {
                    "namn": "Ståndsgård"
                },
                "kalla": {
                    "namn": "SverigesBebyggelse, Blekinge län, 1945-1948"
                }
            },
            {
                "ar_borjan": 1945,
                "ar_slut": null,
                "ar_anm": "Omkring",
                "ag_arr": "Innehavare",
                "typ": null,
                "storlek_herrgard_mtl": null,
                "storlek_har": null,
                "storlek_aker_har": null,
                "gods_mantal": null,
                "gods_hektar": null,
                "gods_aker_hektar": null,
                "taxering": null,
                "brukareforhallande": null,
                "kommentar": null,
                "jordnatur": [
                    {
                        "namn": "kyrkoherdeboställe"
                    },
                    {
                        "namn": "kyrko"
                    }
                ],
                "agare_person": {
                    "namn": "Nils",
                    "efternamn": "Jönsson-Björk",
                    "titel_tjanst": "kyrkoherde",
                    "titel_familj": null
                },
                "maka1_person": {
                    "namn": "Ida",
                    "efternamn": "Johansson",
                    "titel_tjanst": null,
                    "titel_familj": null
                },
                "maka2_person": null,
                "status": {
                    "namn": "Ståndsgård"
                },
                "kalla": {
                    "namn": "SverigesBebyggelse, Blekinge län, 1945-1948"
                }
            }
        ],
        "socken": {
            "namn": "Gammalstorp",
            "harad": {
                "namn": "Listers",
                "landskap": {
                    "namn": "Blekinge"
                }
            }
        }
    },
    {
        "id": 25,
        "toraid": "23044",
        "namn": "Granefors",
        "poster": [
            {
                "ar_borjan": 1945,
                "ar_slut": null,
                "ar_anm": "omkring",
                "ag_arr": "Ägare",
                "typ": null,
                "storlek_herrgard_mtl": null,
                "storlek_har": "153.00",
                "storlek_aker_har": "29.00",
                "gods_mantal": null,
                "gods_hektar": "153.00",
                "gods_aker_hektar": "29.00",
                "taxering": 653700,
                "brukareforhallande": null,
                "kommentar": null,
                "jordnatur": [
                    {
                        "namn": "bruk"
                    }
                ],
                "agare_person": {
                    "namn": "AB Svenska Metallverken",
                    "efternamn": null,
                    "titel_tjanst": null,
                    "titel_familj": null
                },
                "maka1_person": null,
                "maka2_person": null,
                "status": {
                    "namn": "Herrgård"
                },
                "kalla": {
                    "namn": "Sverigesbebyggelse, Blekinge län, 1945-1947"
                }
            }
        ],
        "socken": {
            "namn": "Asarum",
            "harad": {
                "namn": "Bräkne",
                "landskap": {
                    "namn": "Blekinge"
                }
            }
        }
    }
]
```

## Hämta gårdar med sina poster med TORAid

> GET http://svenskaherrgardar.se/api/v1/gard?toraid= 24472&with=post

```
[
    {
        "id": 25,
        "toraid": "23044",
        "namn": "Granefors",
        "poster": [
            {
                "ar_borjan": 1945,
                "ar_slut": null,
                "ar_anm": "omkring",
                "ag_arr": "Ägare",
                "typ": null,
                "storlek_herrgard_mtl": null,
                "storlek_har": "153.00",
                "storlek_aker_har": "29.00",
                "gods_mantal": null,
                "gods_hektar": "153.00",
                "gods_aker_hektar": "29.00",
                "taxering": 653700,
                "brukareforhallande": null,
                "kommentar": null,
                "jordnatur": [
                    {
                        "namn": "bruk"
                    }
                ],
                "agare_person": {
                    "namn": "AB Svenska Metallverken",
                    "efternamn": null,
                    "titel_tjanst": null,
                    "titel_familj": null
                },
                "maka1_person": null,
                "maka2_person": null,
                "status": {
                    "namn": "Herrgård"
                },
                "kalla": {
                    "namn": "Sverigesbebyggelse, Blekinge län, 1945-1947"
                }
            }
        ],
        "socken": {
            "namn": "Asarum",
            "harad": {
                "namn": "Bräkne",
                "landskap": {
                    "namn": "Blekinge"
                }
            }
        }
    }
]
```