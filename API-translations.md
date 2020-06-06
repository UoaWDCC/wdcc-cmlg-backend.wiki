# Description：
- This API is used to get different translations of some words searched by users. 
- key-word is optional, if not given, all words in the database will be returned.
- When given a key-word, the system looks for all words containing the search-key-word, then return all their translations.

## URL: https://cmlgbackend.wdcc.co.nz/translations/{key-word}

## Return: 
### Type: 
JSON<br/>
### Schema:
> [   
&nbsp;&nbsp;&nbsp;&nbsp;{   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"name": "name of word in a specific language",   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"language_id": an integer between 1 and 18,   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"language_name": "name of the language",   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"translation_id": words with same translation id have the same meaning    
&nbsp;&nbsp;&nbsp;&nbsp;}   
]

- Notes:
  - It is guaranteed that 18 translations will be returned for each word found in database. If a translation doesn't exist, `"name": null` is returned for that word object.
  - The language available is in ascending order of language id as shown below: 
 ` zh_cn, pinyin, en_english, it_italiano, arabic, serbian, croatian, russian, de_german, hebrew, fr_french, hu_hungarian, slovak, es_spanish, portugues, turkce, gr_greek, romanian`


***

### Example：
> [   
> &nbsp;&nbsp;&nbsp;&nbsp;{     
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"name": "病毒",   
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "language_id": 1,  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"language_name": "zh_cn",<br/>            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "translation_id": 1            
>    &nbsp;&nbsp;&nbsp;&nbsp; },   
>   &nbsp;&nbsp;&nbsp;&nbsp;  {   
>    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;     "name": "bìngdú",   
>   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      "language_id": 2,   
>   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      "language_name": "pinyin",   
>    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;     "translation_id": 1      
>  &nbsp;&nbsp;&nbsp;&nbsp;   },    
>   &nbsp;&nbsp;&nbsp;&nbsp;  {   
>    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;     "name": "Virus",   
>   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      "language_id": 3,   
>   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      "language_name": "en_english",   
>    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;     "translation_id": 1   
>  &nbsp;&nbsp;&nbsp;&nbsp;   },  
>   &nbsp;&nbsp;&nbsp;&nbsp;  {   
>    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;     "name": "Virus",   
>   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      "language_id": 4,   
>   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      "language_name": "it_italiano",   
>    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;     "translation_id": 1   
>  &nbsp;&nbsp;&nbsp;&nbsp;   },     
>   &nbsp;&nbsp;&nbsp;&nbsp;  {     
>    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;     "name": null,   
>   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      "language_id": 5,   
>   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      "language_name": "arabic",   
>    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;     "translation_id": 1   
>  &nbsp;&nbsp;&nbsp;&nbsp; }   
> ]     

### No words found in database：
> []
