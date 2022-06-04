# WordNet

# Get All Synsets For A Word

To get all synsets for a word we can do the following in a python shell:
```python
>>> from nltk.corpus import wordnet as wn
>>> wn.synsets('picked')
```

This returns 12 sets

``` json
[Synset('pick.v.01'), Synset('pick.v.02'), Synset('blame.v.02'), Synset('pick.v.04'), Synset('pick.v.05'), Synset('clean.v.02'), Synset('pick.v.07'), Synset('foot.v.01'), Synset('pluck.v.04'), Synset('pick.v.10'), Synset('peck.v.01'), Synset('nibble.v.03')]
```
![image](https://user-images.githubusercontent.com/12407183/166255915-c974c0e7-c52d-43d1-99e8-f6472605fd17.png)

We can get the definition of each of these as follows:

```python
>>> for syn in wn.synsets("picked", lang="eng"):
...     print(syn.definition())
... 

select carefully from a group
look for and gather
harass with constant criticism
provoke
remove in small bits
remove unwanted substances from, such as feathers or pits
pilfer or rob
pay for something
pull lightly but sharply with a plucking motion
attack with or as if with a pickaxe of ice or rocky ground, for example
hit lightly with a picking motion
eat intermittently; take small bites of
>>> 
```

## Lemmatisation

Lemmatisation (or lemmatization) in linguistics is the process of grouping together the inflected forms of a word so they can be analysed as a single item, identified by the word's lemma, or dictionary form. 
We can also get the lemmas associated with each definition:

```python
>>> for syn in wn.synsets("picked", lang="eng"):
>>>    print("Definition: {} Lemmas: {}".format( syn.definition(),syn.lemmas()))

Definition: select carefully from a group Lemmas: [Lemma('pick.v.01.pick')]
Definition: look for and gather Lemmas: [Lemma('pick.v.02.pick'), Lemma('pick.v.02.pluck'), Lemma('pick.v.02.cull')]
Definition: harass with constant criticism Lemmas: [Lemma('blame.v.02.blame'), Lemma('blame.v.02.find_fault'), Lemma('blame.v.02.pick')]
Definition: provoke Lemmas: [Lemma('pick.v.04.pick')]
Definition: remove in small bits Lemmas: [Lemma('pick.v.05.pick')]
Definition: remove unwanted substances from, such as feathers or pits Lemmas: [Lemma('clean.v.02.clean'), Lemma('clean.v.02.pick')]
Definition: pilfer or rob Lemmas: [Lemma('pick.v.07.pick')]
Definition: pay for something Lemmas: [Lemma('foot.v.01.foot'), Lemma('foot.v.01.pick')]
Definition: pull lightly but sharply with a plucking motion Lemmas: [Lemma('pluck.v.04.pluck'), Lemma('pluck.v.04.plunk'), Lemma('pluck.v.04.pick')]
Definition: attack with or as if with a pickaxe of ice or rocky ground, for example Lemmas: [Lemma('pick.v.10.pick'), Lemma('pick.v.10.break_up')]
Definition: hit lightly with a picking motion Lemmas: [Lemma('peck.v.01.peck'), Lemma('peck.v.01.pick'), Lemma('peck.v.01.beak')]
Definition: eat intermittently; take small bites of Lemmas: [Lemma('nibble.v.03.nibble'), Lemma('nibble.v.03.pick'), Lemma('nibble.v.03.piece')]
```

We can get the names associated with each lemma for each synset

```python
>>> for syn in wn.synsets("picked", lang="eng"):
...     for l in syn.lemmas():
...             print("Definition: {} Lemmas: {}".format( syn.definition(),l.name()))
... 
Definition: select carefully from a group Lemmas: pick
Definition: look for and gather Lemmas: pick
Definition: look for and gather Lemmas: pluck
Definition: look for and gather Lemmas: cull
Definition: harass with constant criticism Lemmas: blame
Definition: harass with constant criticism Lemmas: find_fault
Definition: harass with constant criticism Lemmas: pick
Definition: provoke Lemmas: pick
Definition: remove in small bits Lemmas: pick
Definition: remove unwanted substances from, such as feathers or pits Lemmas: clean
Definition: remove unwanted substances from, such as feathers or pits Lemmas: pick
Definition: pilfer or rob Lemmas: pick
Definition: pay for something Lemmas: foot
Definition: pay for something Lemmas: pick
Definition: pull lightly but sharply with a plucking motion Lemmas: pluck
Definition: pull lightly but sharply with a plucking motion Lemmas: plunk
Definition: pull lightly but sharply with a plucking motion Lemmas: pick
Definition: attack with or as if with a pickaxe of ice or rocky ground, for example Lemmas: pick
Definition: attack with or as if with a pickaxe of ice or rocky ground, for example Lemmas: break_up
Definition: hit lightly with a picking motion Lemmas: peck
Definition: hit lightly with a picking motion Lemmas: pick
Definition: hit lightly with a picking motion Lemmas: beak
Definition: eat intermittently; take small bites of Lemmas: nibble
Definition: eat intermittently; take small bites of Lemmas: pick
Definition: eat intermittently; take small bites of Lemmas: piece
>>> 
>>> 
>>> 
>>> 
>>> for syn in wn.synsets("picked", lang="eng"):
...     for l in syn.lemmas():
...             print("Synset Definition: {}, Lemmas Names: {}".format( syn.definition(),l.name()))
... 
Synset Definition: select carefully from a group, Lemmas Names: pick
Synset Definition: look for and gather, Lemmas Names: pick
Synset Definition: look for and gather, Lemmas Names: pluck
Synset Definition: look for and gather, Lemmas Names: cull
Synset Definition: harass with constant criticism, Lemmas Names: blame
Synset Definition: harass with constant criticism, Lemmas Names: find_fault
Synset Definition: harass with constant criticism, Lemmas Names: pick
Synset Definition: provoke, Lemmas Names: pick
Synset Definition: remove in small bits, Lemmas Names: pick
Synset Definition: remove unwanted substances from, such as feathers or pits, Lemmas Names: clean
Synset Definition: remove unwanted substances from, such as feathers or pits, Lemmas Names: pick
Synset Definition: pilfer or rob, Lemmas Names: pick
Synset Definition: pay for something, Lemmas Names: foot
Synset Definition: pay for something, Lemmas Names: pick
Synset Definition: pull lightly but sharply with a plucking motion, Lemmas Names: pluck
Synset Definition: pull lightly but sharply with a plucking motion, Lemmas Names: plunk
Synset Definition: pull lightly but sharply with a plucking motion, Lemmas Names: pick
Synset Definition: attack with or as if with a pickaxe of ice or rocky ground, for example, Lemmas Names: pick
Synset Definition: attack with or as if with a pickaxe of ice or rocky ground, for example, Lemmas Names: break_up
Synset Definition: hit lightly with a picking motion, Lemmas Names: peck
Synset Definition: hit lightly with a picking motion, Lemmas Names: pick
Synset Definition: hit lightly with a picking motion, Lemmas Names: beak
Synset Definition: eat intermittently; take small bites of, Lemmas Names: nibble
Synset Definition: eat intermittently; take small bites of, Lemmas Names: pick
Synset Definition: eat intermittently; take small bites of, Lemmas Names: piece
```

## Checking if Nouns related to a Verb contain a particular Synset

```python
nouns_found=nounify(creator,person)

def nounify(verb_word, target_synset):
    set_of_related_nouns = set()

    for lemma in wn.lemmas(wn.morphy(verb_word, wn.VERB), pos="v"):
        for related_form in lemma.derivationally_related_forms():
            for synset in wn.synsets(related_form.name(), pos=wn.NOUN):
                if wn.synset(target_synset) in synset.closure(lambda s:s.hypernyms()):
                    set_of_related_nouns.add(synset)

    return set_of_related_nouns
```


## How to get all parts of speech designations for a given word

```python



from nltk.corpus import wordnet
spacy_tag_map = {
    'n': 'NN',
    's': 'JJ',
    'a': 'JJ',
    'r': 'RB',
    'v': 'VB'
}


def find_all_synonyms_for_word(target):

    synonyms = wordnet.synsets(target)
    allSynSet = set()
    for synset in synonyms:
        word = synset.name().split('.')[0]
        allSynSet.add(word)
    return list(allSynSet)


def find_all_pos_for_word(target):
    wordnet_tag_map = {
        'n': 'Noun',
        's': 'Adjective',
        'a': 'Adjective',
        'r': 'Adverb',
        'v': 'Verb'
    }
    synonyms = wordnet.synsets(target)
    partsOfSpeech = set()
    for synset in synonyms:
        fullName = synset.name()
        pos = synset.pos()
        partOfSpeech = wordnet_tag_map.get(synset.pos())
        word = synset.name().split('.')[0]
        if(word == target):
            partsOfSpeech.add(partOfSpeech)
        return list(partsOfSpeech)


word = "great"
partsOfSpeech = find_all_pos_for_word(word)
for pos in partsOfSpeech:
    print(f'Word: {word}, Part Of Speech: {pos}')
synonyms = find_all_synonyms_for_word(word)
for eachWord in synonyms:
    print(f'Word: {word}, Synonyms: {eachWord}')

```