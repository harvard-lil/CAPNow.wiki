Recording this for posterity: it's unclear at this point the best way to store the relationship between `Proof`s and the things they can be proofs for -- `Volume.front_matter_proofs`, `Volume.back_matter_proofs`, `Case.proofs`.

Anastasia and I drew this picture to show the various options Django has for recording this relationship, none of which are perfect:

![](http://i.imgur.com/O4qEuQi.jpg)

Currently we're sticking with the third option, which uses m2m relationships.