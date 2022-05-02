# WordNet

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


# Research
* Words: https://describingwords.io/
* Style: https://github.com/Hassaan-Elahi/Writing-Styles-Classification-Using-Stylometric-Analysis
* Grammar Check: https://rapidapi.com/grammarbot/api/grammarbot/pricing



