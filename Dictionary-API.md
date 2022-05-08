# Merriam-Webster Dictionary API

The Merriam-Webster Dictionary API gives developers access to a comprehensive resource of dictionary and thesaurus content as well as specialized medical, Spanish, ESL, and student-friendly vocabulary.

## To Query a Word

''' pyhton
import json
import requests

def get_dictionary_response(word):
    """
    Query Webster's Thesaurus API
    :param word: query's word
    :return: definitions, examples, antonyms, synonyms
    """
    word_list = []

    api_key = "e82a0fd3-b01d-4309-8fe6-636a573c026f"
    url = f"https://www.dictionaryapi.com/api/v3/references/thesaurus/json/{word}?key={api_key}"
    response = requests.get(url)
    index = 0
    api_response = json.loads(response.text)
    if response.status_code == 200:
        for data in api_response:
            definition = "sorry, no definition is available."
            example = "sorry, no examples are available."
            synonyms = ["sorry, no synonyms are available."]
            antonyms = ["sorry, no antonyms are available."]
            try:
                if word in data["meta"]["id"]:
                    try:
                        if len(data["meta"]["syns"]) != 0:
                            synonyms = data["meta"]["syns"][0]
                        if len(data["meta"]["ants"]) != 0:
                            antonyms = data["meta"]["ants"][0]
                        for results in data["def"][0]["sseq"][0][0][1]["dt"]:
                            if results[0] == "text":
                                definition = results[1]
                            if results[0] == "vis":
                                example = results[1][0]["t"].replace("{it}", "*").\
                                    replace("{/it}", "*")
                    except KeyError as e:
                        print(e)
            except TypeError as e:
                print(e)
            word_metadata = {}  # dictionary
            word_metadata["meaning"] = definition
            word_metadata["examples"] = example
            word_metadata["antonyms"] = antonyms
            word_metadata["synonyms"] = synonyms
            word_list.append(word_metadata)
            index = index + 1
            # break

    return word_list

print("Synonyms")
synonyms = []
for index in range(len(word_list)):
    for word in word_list[index]["synonyms"]:
        synonyms.append(word)
    # print("{}:    {}".format(index, word_list[index]["synonyms"]))
print(set(synonyms))
```

This gives the following output

``` bash
0:  key :meaning   meta data : singled out from a number or group as more to one's liking 
0:  key :examples   meta data : a *picked* group of people for the project
0:  key :antonyms   meta data : ['sorry, no antonyms are available.']
0:  key :synonyms   meta data : ['cherry-picked', 'choice', 'chosen', 'elect', 'favored', 'favorite', 'first-line', 'handpicked', 'preferred', 'select', 'selected']
1:  key :meaning   meta data : to catch or collect (a crop or natural resource) for human use 
1:  key :examples   meta data : *pick* peas and beans from the garden for dinner
1:  key :antonyms   meta data : ['declined', 'refused', 'rejected', 'turned down']
1:  key :synonyms   meta data : ['gathered', 'harvested', 'reaped']
2:  key :meaning   meta data : sorry, no definition is available.
2:  key :examples   meta data : sorry, no examples are available.
2:  key :antonyms   meta data : ['sorry, no antonyms are available.']
2:  key :synonyms   meta data : ['sorry, no synonyms are available.']
3:  key :meaning   meta data : being clean and in good order 
3:  key :examples   meta data : if your room is all *picked up*, you can go to the party
3:  key :antonyms   meta data : ['disheveled', 'disordered', 'disorderly', 'messy', 'mussed', 'mussy', 'sloven', 'slovenly', 'unkempt', 'untidy']
3:  key :synonyms   meta data : ['antiseptic', 'bandbox', 'crisp', 'groomed', 'kempt', 'neat', 'orderly', 'prim', 'shipshape', 'smug', 'snug', 'tidied', 'tidy', 'trig', 'trim', 'uncluttered', 'well-groomed']
4:  key :meaning   meta data : as in {it}picked up{/it}, {it}made out{/it}
4:  key :examples   meta data : sorry, no examples are available.
4:  key :antonyms   meta data : ['disregarded', 'ignored', 'neglected', 'overpassed', 'passed over', 'missed', 'overlooked']
4:  key :synonyms   meta data : ['identified', 'made out', 'picked up', 'beheld', 'caught', 'descried', 'discerned', 'distinguished', 'espied', 'eyed', 'looked (at)', 'noted', 'noticed', 'observed', 'perceived', 'regarded', 'remarked', 'saw', 'sighted', 'spied', 'spotted', 'viewed', 'witnessed', 'attended (to)', 'considered', 'heeded', 'marked', 'minded', 'studied', 'watched', 'examined', 'inspected', 'scanned', 'scrutinized', 'surveyed', 'glanced (at)', 'glimpsed', 'peered (at)']
5:  key :meaning   meta data : as in {it}weeded (out){/it}, {it}winnowed (out){/it}
5:  key :examples   meta data : sorry, no examples are available.
5:  key :antonyms   meta data : ['average', 'common', 'commonplace', 'ordinary', 'run-of-the-mill']
5:  key :synonyms   meta data : ['culled', 'screened', 'weeded (out)', 'winnowed (out)', 'exclusive', 'fashionable', 'cherry-picked', 'choice', 'chosen', 'elect', 'favored', 'favorite', 'first-line', 'handpicked', 'picked', 'preferred', 'select', 'selected']
6:  key :meaning   meta data : as in {it}checked (out){/it}, {it}pored (over){/it}
6:  key :examples   meta data : sorry, no examples are available.
6:  key :antonyms   meta data : ['skimmed', 'missed']
6:  key :synonyms   meta data : ['audited', 'checked (out)', 'conned', 'examined', 'inspected', 'overlooked', 'oversaw', 'reviewed', 'scanned', 'scrutinized', 'surveyed', 'viewed', 'delved (into)', 'explored', 'investigated', 'plumbed', 'probed', 'researched', 'studied', 'noticed', 'observed', 'watched', 'reinspected', 'rereviewed', 'resurveyed', 'combed', 'perused', 'pored (over)', 'analyzed', 'dissected', 'parsed', 'categorized', 'classified']
7:  key :meaning   meta data : to stop, seize, or interrupt while in progress or on course 
7:  key :examples   meta data : *picked off* more passes than any other player in the division
7:  key :antonyms   meta data : ['sorry, no antonyms are available.']
7:  key :synonyms   meta data : ['blocked', 'intercepted', 'interdicted']
8:  key :meaning   meta data : to acquire complete knowledge, understanding, or skill in 
8:  key :examples   meta data : he has a knack for *picking up* a language in a few weeks
8:  key :antonyms   meta data : ['unlearned']
8:  key :synonyms   meta data : ['got', 'learned', 'mastered']
9:  key :meaning   meta data : to subject (someone) to constant scoldings and sharp reminders 
9:  key :examples   meta data : Stop *picking at* your sister.
9:  key :antonyms   meta data : ['sorry, no antonyms are available.']
9:  key :synonyms   meta data : ['dogged', 'henpecked', 'hounded', 'nagged', 'needled', 'pecked (at)']
Synonyms
{'analyzed', 'trig', 'shipshape', 'descried', 'watched', 'witnessed', 'tidy', 'surveyed', 'minded', 'classified', 'glanced (at)', 'researched', 'explored', 'conned', 'sighted', 'groomed', 'heeded', 'harvested', 'audited', 'looked (at)', 'made out', 'resurveyed', 'interdicted', 'regarded', 'nagged', 'perceived', 'elect', 'needled', 'glimpsed', 'rereviewed', 'perused', 'delved (into)', 'reaped', 'examined', 'reviewed', 'crisp', 'discerned', 'winnowed (out)', 'kempt', 'reinspected', 'tidied', 'favorite', 'spotted', 'noted', 'favored', 'distinguished', 'dogged', 'henpecked', 'blocked', 'remarked', 'snug', 'neat', 'pecked (at)', 'investigated', 'picked up', 'preferred', 'choice', 'screened', 'hounded', 'marked', 'studied', 'dissected', 'got', 'beheld', 'exclusive', 'chosen', 'checked (out)', 'first-line', 'saw', 'mastered', 'combed', 'trim', 'probed', 'picked', 'peered (at)', 'espied', 'select', 'orderly', 'prim', 'parsed', 'pored (over)', 'considered', 'weeded (out)', 'bandbox', 'oversaw', 'well-groomed', 'noticed', 'learned', 'plumbed', 'intercepted', 'scanned', 'scrutinized', 'gathered', 'inspected', 'eyed', 'viewed', 'smug', 'uncluttered', 'cherry-picked', 'sorry, no synonyms are available.', 'observed', 'categorized', 'culled', 'selected', 'antiseptic', 'handpicked', 'spied', 'fashionable', 'overlooked', 'attended (to)', 'caught', 'identified'}
```

