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


# Research
* Words: https://describingwords.io/
* Style: https://github.com/Hassaan-Elahi/Writing-Styles-Classification-Using-Stylometric-Analysis
* Grammar Check: https://rapidapi.com/grammarbot/api/grammarbot/pricing



