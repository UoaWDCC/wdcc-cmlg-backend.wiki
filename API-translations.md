# Description：
- This API is used to get different translations of words searched by users. 
- The sequence parameter is required, it represents a number associated with each request to the endpoint.
- The key-word is optional, if not given, the first 10 rows of words in the database will be returned.
- When given a key-word, the system looks for all words containing the searched-key-word, then return all their translations.
- The pageNum parameter is required when displaying a certain number of rows per page. 
- The pageRow parameter is optional. It's indicated the number of rows per page. The default value is 10. It will become "all" to display all data at once. 

## URL: https://cmlgbackend.wdcc.co.nz/api/translations?sequence=xxx&word=xxx&pageNum=2&pageRow=all

## Return: 
### Type: 
JSON<br/>
### Schema:
```
{
    "sequence": "integer that is unique to each request",
    "data": [
        {
            "name": "name of word in a specific language",
            "language_id": "an integer between 1 and 18",
            "language_name": "name of the language",
            "translation_id": "words with same translation id have the same meaning"
        }
    ],
    totalPageNum: " the number of pages that are required for a certain number of rows"
}
```

- Notes:
  - It is guaranteed that 18 translations will be returned for each word found in database. If a translation doesn't exist, `"name": null` is returned for that word object.
  - The language available is in ascending order of language id as shown below: 
 ` zh_cn, pinyin, en_english, it_italiano, arabic, serbian, croatian, russian, de_german, hebrew, fr_french, hu_hungarian, slovak, es_spanish, portugues, turkce, gr_greek, romanian`


***

### Example：
```
{
    "sequence": "1",
    "data": { [
        {
            "name": "病毒",
            "language_id": 1,
            "language_name": "zh_cn",
            "translation_id": 1
        },
        {
            "name": "bìngdú",
            "language_id": 2,
            "language_name": "pinyin",
            "translation_id": 1
        },
        {
            "name": "Virus",
            "language_id": 3,
            "language_name": "en_english",
            "translation_id": 1
        },
        {
            "name": "Virus",
            "language_id": 4,
            "language_name": "it_italiano",
            "translation_id": 1
        },
        {
            "name": null,
            "language_id": 4,
            "language_name": "arabic",
            "translation_id": 1
        }
    ],
    totalPageNum: 12
  }

}  
```
### No words found in database：
```
{
    "sequence": "1",
    "data": {
           data:[],
           totalPageNum: 0
    }
}
```
