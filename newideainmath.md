# 1. A new way to measure proof theoretic strength of axiom system

as far as we know PTO, proof theoretic ordinal, is doing it's job good. It smoothly measure strength in such abitary system.

But it breaks right at the moment when system are strong enough to establish it's own proper class

like ZF, ZFC which is cannot be measured by using countable ordinal. It uses *Inaccessible Ordinal*.

so I think of a new way to measure it

Strength (systemA) = min{n,BB(n) is independent from systemA}

Strength (PA) <= 173
Strength (ZFC) <= 192
Strength (Lean 4 with standard axioms of CIC) <= 439

Instead of using proof theoretic ordinal, we use Turing machines.

sb in aperio and googology sever
some property that is derived from the definition 

- if Strength (A) = N then all Turing machines with length less than N is probable in A

this is crucial, since combining with kolmogorov complexity could result in sth cool, that I haven't try

- knowing the exact strength of 2 system (or at least, Thier bounds sufficiently) can declare with one is stronger.

well this a dead end since someone pointed out the weakness 


sure I guess, but

(a) due to the way that these independent TMs are constructed, this is more a measure of how complex the axioms of a theory are to write down than how strong they are
and
(b) the scale given by PTO is more "fine grained"