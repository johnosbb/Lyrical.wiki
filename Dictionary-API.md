# Merriam-Webster Dictionary API

The Merriam-Webster Dictionary API gives developers access to a comprehensive resource of dictionary and thesaurus content as well as specialized medical, Spanish, ESL, and student-friendly vocabulary.

## To Query a Word

''' pyhton
import json
import requests

ef get_dictionary_response(word):
    """
    Query Webster's Thesaurus API
    :param word: query's word
    :return: definitions, examples, antonyms, synonyms
    """
    word_list = []

    definition = "sorry, no definition is available."
    example = "sorry, no examples are available."
    synonyms = ["sorry, no synonyms are available."]
    antonyms = ["sorry, no antonyms are available."]
    api_key = "e82a0fd3-b01d-4309-8fe6-636a573c026f"
    url = f"https://www.dictionaryapi.com/api/v3/references/thesaurus/json/{word}?key={api_key}"
    response = requests.get(url)
    index = 0
    api_response = json.loads(response.text)
    if response.status_code == 200:
        for data in api_response:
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


word_list = get_dictionary_response("picked")
for index in range(len(word_list)):
    for key in word_list[index]:
        print("{}:  {}   {}".format(index, key, word_list[index][key]))
```

This gives the following output

``` bash
0:  meaning   singled out from a number or group as more to one's liking 
0:  examples   a *picked* group of people for the project
0:  antonyms   ['sorry, no antonyms are available.']
0:  synonyms   ['cherry-picked', 'choice', 'chosen', 'elect', 'favored', 'favorite', 'first-line', 'handpicked', 'preferred', 'select', 'selected']
1:  meaning   to catch or collect (a crop or natural resource) for human use 
1:  examples   *pick* peas and beans from the garden for dinner
1:  antonyms   ['declined', 'refused', 'rejected', 'turned down']
1:  synonyms   ['gathered', 'harvested', 'reaped']
2:  meaning   to catch or collect (a crop or natural resource) for human use 
2:  examples   *pick* peas and beans from the garden for dinner
2:  antonyms   ['declined', 'refused', 'rejected', 'turned down']
2:  synonyms   ['gathered', 'harvested', 'reaped']
3:  meaning   being clean and in good order 
3:  examples   if your room is all *picked up*, you can go to the party
3:  antonyms   ['disheveled', 'disordered', 'disorderly', 'messy', 'mussed', 'mussy', 'sloven', 'slovenly', 'unkempt', 'untidy']
3:  synonyms   ['antiseptic', 'bandbox', 'crisp', 'groomed', 'kempt', 'neat', 'orderly', 'prim', 'shipshape', 'smug', 'snug', 'tidied', 'tidy', 'trig', 'trim', 'uncluttered', 'well-groomed']
4:  meaning   as in {it}picked up{/it}, {it}made out{/it}
4:  examples   if your room is all *picked up*, you can go to the party
4:  antonyms   ['disregarded', 'ignored', 'neglected', 'overpassed', 'passed over', 'missed', 'overlooked']
4:  synonyms   ['identified', 'made out', 'picked up', 'beheld', 'caught', 'descried', 'discerned', 'distinguished', 'espied', 'eyed', 'looked (at)', 'noted', 'noticed', 'observed', 'perceived', 'regarded', 'remarked', 'saw', 'sighted', 'spied', 'spotted', 'viewed', 'witnessed', 'attended (to)', 'considered', 'heeded', 'marked', 'minded', 'studied', 'watched', 'examined', 'inspected', 'scanned', 'scrutinized', 'surveyed', 'glanced (at)', 'glimpsed', 'peered (at)']
5:  meaning   as in {it}weeded (out){/it}, {it}winnowed (out){/it}
5:  examples   if your room is all *picked up*, you can go to the party
5:  antonyms   ['average', 'common', 'commonplace', 'ordinary', 'run-of-the-mill']
5:  synonyms   ['culled', 'screened', 'weeded (out)', 'winnowed (out)', 'exclusive', 'fashionable', 'cherry-picked', 'choice', 'chosen', 'elect', 'favored', 'favorite', 'first-line', 'handpicked', 'picked', 'preferred', 'select', 'selected']
6:  meaning   as in {it}checked (out){/it}, {it}pored (over){/it}
6:  examples   if your room is all *picked up*, you can go to the party
6:  antonyms   ['skimmed', 'missed']
6:  synonyms   ['audited', 'checked (out)', 'conned', 'examined', 'inspected', 'overlooked', 'oversaw', 'reviewed', 'scanned', 'scrutinized', 'surveyed', 'viewed', 'delved (into)', 'explored', 'investigated', 'plumbed', 'probed', 'researched', 'studied', 'noticed', 'observed', 'watched', 'reinspected', 'rereviewed', 'resurveyed', 'combed', 'perused', 'pored (over)', 'analyzed', 'dissected', 'parsed', 'categorized', 'classified']
7:  meaning   to stop, seize, or interrupt while in progress or on course 
7:  examples   *picked off* more passes than any other player in the division
7:  antonyms   ['skimmed', 'missed']
7:  synonyms   ['blocked', 'intercepted', 'interdicted']
8:  meaning   to acquire complete knowledge, understanding, or skill in 
8:  examples   he has a knack for *picking up* a language in a few weeks
8:  antonyms   ['unlearned']
8:  synonyms   ['got', 'learned', 'mastered']
9:  meaning   to subject (someone) to constant scoldings and sharp reminders 
9:  examples   Stop *picking at* your sister.
9:  antonyms   ['unlearned']
9:  synonyms   ['dogged', 'henpecked', 'hounded', 'nagged', 'needled', 'pecked (at)']

```

