### Reference Information:

 - [Perl Hangul.pm](http://search.cpan.org/~sadahiro/Lingua-KO-Hangul-Util-0.27/Util.pm): parser code sample
 - [Wikipedia](http://en.wikipedia.org/wiki/Korean_language_and_computers#Hangul_in_Unicode): unicode rules
 - [Korean.go.kr](http://www.korean.go.kr/eng_new/document/roman/roman_01.jsp): government official romanization standard
 - [KoreanLanguageNerd.com](http://www.koreanlanguagenerd.com/hangul/lecture-4): batchim exception rules (4-6)



### History of Hangul Romanization

The Hangul writing system is widely praised for its elegance: it is consistent, compact, and easy to learn.

Yet most westerner's first encounter with the Korean language is not with Hangul letters ("서울"), but in Romanized form ("Seoul"). In this form, they tend to mangle the pronunciation, to the dismay of native Koreans.

Why this discrepancy?

The problem lies with the romanization system for Hangul, fundamentally based on the [Mccune-Reischauer](http://en.wikipedia.org/wiki/McCune%E2%80%93Reischauer), developed in 1932.

Although MR was replaced in 2002 by the [Revised Romanization](http://en.wikipedia.org/wiki/Revised_Romanization_of_Korean) system, the changes mostly focused on consonants, e.g.:

```
한글		MR		=> RR
====================
부산		Pusan	=> Busan
대구		Taegu	=> Daegu
```


### Critique of current system

The MR -> RR change did not sufficiently address the vowels.

While Vowels written in Hangul are consistent, unique and comprehensible, they become more difficult in Romanization for a number of reasons:

 1. Hangul vowels differences are subtle to untrained western ears (의, 외, 왜, etc)
 2. Hangul vowels are consistent, but Romanized vowels less so (서 is sometimes "seo", other times "suh")
 3. Hangul makes syllable alignment is clear-cut, but Romanization does not ("Yeouido" mispronounced as "ye-o-u-i-do" vs. "yeo-ui-do")


### Proposed New Solution

For the above reasons, the romanization standard rests on the following features:

 1. each vowel's romanization is optimized for consistent, accurate, and intuitive pronunciation to a contemporary western speaker (아: "a" => "ah")
 2. if 2 different vowels have the same pronunciation, they may have the same romanization. We sacrifice uniqueness to gain simplicity
 3. syllable alignment will be explicitly denoted by hyphenation ("seoul" => "suh-ool")





- - -





# Technical Details of Solution

### Running: pass in string via web

 - setup Tomcat server on your local machine
 - see [here](http://www.coreservlets.com/Apache-Tomcat-Tutorial/tomcat-7-with-eclipse.html) for instructions on IDE integration
 - build war via 'mvn package'
 - copy 'hangul.war' to 'webapp' directk ory of tomcat
 - go to [http://localhost:8080/hangul/hangul.jsp]
 - type and submit text into the form (can span multiple lines and mix hangul with non-hangul)


### Running: pass in file via cmd

 - repository:	Git / GitHub
 - language:	Java
 - build:		Maven
 - main:		com.dragoncrane.hangul.Prototype
 - arg1:		path to hangul input - must be on classpath (eg "/data/input.txt")
 - arg2:		absolute path to romanized output (eg "C:\dave\output.txt")
 - execution:	run "mvn test" on command line (uses exec-maven-plugin)

### Table of Vowels: Hangul vs. RR vs. New

Basic Vowels

```
한글		RR		New
===		===		===
아		a		ah
어		eo		uh
오		o		oh
우		u		oo
으		eu		u		# pronounce very briefly
이		i		ee
```

Basic Y-vowels

```
한글		RR		New
===		===		===
야		ya		yah
여		yeo		yuh
요		yo		yoh
유		yu		yoo
```

Compound Vowels

```
한글		RR		New
===		===		===
애		ae		eh
에		e		ay
외		oe		weh
위		w		wee
```

Compound Y-Vowels

```
한글		RR		New
===		===		===
얘		yae		yeh
예		ye		yay
```

Dipthongs/Tripthongs

```
한글		RR		New
===		===		===
와		wa		wah
왜		wae		weh
워		wo		wuh
웨		we		way
의		ui		uee
```
