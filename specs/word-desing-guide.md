# Words Design Guide

This documents it's for have some important points listed of how
I will design the words, and to can keep the consistency of the
lang and avoid iregularities, theses is going to rules and
not only advicements.

* Note: The examples of words, structures, meanings of double 
vowels, and other implementation details are subject to change
in the actual implementation. *

- The lang have a important diference between vowels and consonants,
because on bassicaly all languagues that uses latin abecedary or 
variants of it, are mainly based on create pauses between the speaking,
but Reglang not works as that, here a word NEVER starts with a vowel, 
only with consonants, and vowels change a bit the meaning of general 
constant unions, example "Qr[]" is for numbers, but the vowels it's
saying what number are you talking about, 
example: Qra = 1, Qre = 2, Qri = 3, ...

- The lang was designed to be very inclusive about gender and
pronouns, so, the followed things always starts witch one of those
letters: M/F/X (Male, Female, No/Uknow Gender, or Groups with 
both genders), Subjects, Professions and Animals, example, take 
it a proffesion word from English, Police, had three forms depends 
the gender: Molice, Folice, Xolice or with animals, 
using Dog for example: Mog, Fog, Xog.

- The vowels repetition is very important and for speak, NOT have 
another way to pronunce it like in English, here you repeat the
vowels twice or even more, depends how many had the word, 
and algthout the fact of repeat vowels had no only one mean by itself, 
always works as a some type of extention, example with numbers, 
had 5 vowels so Qre = 5, but to can represent the rest of 4 digits 
of base 10 and 0, need a extention: Qraa = 6, Qree = 7, ... algthout 
had no general rule, something that is very important is the 
consistency on a group of consonants, example with Qr[] the
repeat is just an extention with 0 special case (Qruu = 0), 
but with subjets the repeat mean that you are talking about 
you or a group with you, example: Xa = Ungender "You", 
Xaa = Ungender "I", Xo = Ungender "They", Xoo = Ungender "We"

-  Accented vowels (e.g., ó) are used strictly as non-semantic 
sound buffers to ease pronunciation and speech flow. An accented
vowel provides phonetic rhythm without changing or parameterizing 
the semantic meaning of the consonant root. For example, in "Hóla", 
the accented vowel "ó" is purely a phonetic sound buffer, 
whereas the final unaccented vowel "a" is a parameterizable 
semantic vowel.
