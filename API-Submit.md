![datamonkey_logo](https://www.datamonkey.org/assets/img/header-logo.svg)

API Job Submission
=========

Common API format
------------
Method: POST

Body: JSON

Response: JSON

FEL
------------
- Requires annotated NWK tree
Example Body:
```
{
  "method": "FEL",
  "fastaLoc": "URL TO DOWNLOAD LINK",
  "gencodeid": "Universal",
  "fileExtension": "fasta",
  "mail": "email@gmail.com",
  "ds_variation": 1,
  "nwk_tree": "(((((((TREESPARROW_HENAN_1_2004{FG}:0.0111333782927653,TREESPARROW_HENAN_3_2004:0.006193745941169043):0.0009956664967877545,TREESPARROW_HENAN_4_2004:0.004351652686857959):0.002267763895256407,(CHICKEN_HEBEI_326_2005:0.02100885319673648,(SWINE_ANHUI_2004:0.007702393698306516,TREESPARROW_HENAN_2_2004:0.00906278098731238):0.002095219592954275):0.003887237703073042):0.003404921392531202,(((CHICKEN_HONGKONG_915_97:0,(GOOSE_HONGKONG_W355_97:0,DUCK_HONGKONG_Y283_97:0.002798420018760263):0.002899766890966483):0.001306376767766534,HONGKONG_97_98:0.003844928589233716):0.000182535836694054,HONGKONG_538_97:0):0.02096173714686362):0.003130608143291779,(((DUCK_GUANGZHOU_20_2005:0.006299389645455026,GOOSE_SHANTOU_2216_2005:0.006207842095177651):0.002530613798219486,PEREGRINEFALCON_HK_D0028_2004:0.003608296348267232):0.003288900909856382,CK_HK_WF157_2003:0.00663129750258774):0.004655295319725731):0.0116808817874948,(((HUMAN_VIETNAM_CL105_2005:0.006521522005742001,DUCK_VIETNAM_376_2005:0.007877615936285868):0.001967887030302483,VIETNAM_3062_2004:0.001641397323851184):0.0003125512332168847,MALLARD_VIETNAM_16_2003:0.003244216605281072):0.0004125980823087554):0.0003400912533471183,CHICKEN_THAILAND_KANCHANABURI_CK_160_2005:0.006168335080088849,DUCK_VIETNAM_272_2005:0.009465302724994452)",
  "analysis_type": 0
}
```
Example Reply:
```
{
    "time_stamp": "2020-06-23T20:51:07.530Z",
    "id": "5ef26b3bb0e8f0fd7c10e50d",
    "status": "queue",
    "url": "datamonkey.org/fel/5ef26b3bb0e8f0fd7c10e50d"
}
```

GARD
------------
Example Body:
```
{
  "method": "GARD",
  "fastaLoc": "URL TO DOWNLOAD LINK",
  "mail": "email@email.com",
  "gencodeid": "Universal",
  "fileExtension": "fasta",
  "site_to_site_variation": "None",
  "rate_classes": 2
}
```
Example Reply:
```
{
    "time_stamp": "2020-06-23T20:51:42.763Z",
    "id": "5ef26b5eb0e8f0fd7c10e53d",
    "status": "queue",
    "url": "datamonkey.org/gard/5ef26b5eb0e8f0fd7c10e53d"
}
```

MEME
------------
Example Body:
```
{
  "method": "MEME",
  "fastaLoc": "URL TO DOWNLOAD LINK",
   "mail": "email@email.com",
  "gencodeid": "Universal",
  "fileExtension": "fasta"
}
```
Example Reply:
```
{
    "time_stamp": "2020-06-23T20:51:57.298Z",
    "id": "5ef26b6db0e8f0fd7c10e555",
    "status": "queue",
    "url": "datamonkey.org/meme/5ef26b6db0e8f0fd7c10e555"
}
```