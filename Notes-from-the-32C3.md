# Introduction

_At the [32C3](https://events.ccc.de/congress/2015/wiki/Main_Page), we had two spontanous meetings to advance the Gendentity project. We wanted to focus on something that we could implement, or at least specify, **right now**._

_We came up with some notes (original version [here](http://pad.someserver.de/ep/pad/view/gendentity/G2kwJVPa79)), and I'll try to enrich them with some context now._

## Why represent gender in software?

So we focused on gender representation in software. This is not the whole scope of the project, but one important aspect.

When software asks their users for their gender, this may be for several reasons. A lot of users conform to one of the traditional genders "male" or "female", and for them, the reasons might not matter, because it is easier to just answer with one of these options. 

For people outside that strict binary, the answer might depend on the context, that is, how the data will be used. For example, someones answer might be "male" in one context, "female" in another, and "nonbinary afab" in yet another.

Can there be a way to answer this question in a _general_ way, independant of the context, and then apply the context automatically to get _specific_ answers?

## Gender as a complex data structure

So gender is not binary, but it's even more than an enum - more than a fixed set of atomic values. It's a complex (data) structure, containing several aspects that might be independant from each other. Furthermore, the _available options_ might differ between countries / legislations, and languages, but a single person might act across those borders.

 * Legal gender -> per country
 * pronouns -> per language
 * Title for address -> per language
 * etc.


# Priority lists

There's a large number of possibly pronouns and identities, and some software might only support a sub-set of it. Also, a single person might identify in multiple ways, but to a varying degree.

Therefore, we suggest ordered list like `[thon, they, she]`, meaning _I prefer `thon`, but if the software does not know the `thon` pronoun, I'm also ok with `they`, and if that is also not possible, the fallback should be `she`_.

# Complex data and simple representation

We assume that even though **gender is a complex value**, most components of a complex (distributed, modular, multi-platform, multi-programming-language, localized) software project can handle the **gender as an atomic value**, passing it around between components that treat gender as opaque / a black box.

Then there might be specific components that need to actually _understand_ the gender concept, using some of the data in it, or transforming it by applying context.

For all the data structures, there might be several encodings 

* in (non-)relational data bases
* binary encodings (_binary_ as in _not limited to textual representations like ASCII_)
* textual represenations
  * JSON
  * XML
  * YAML
* in-memory objects
  * custom data types
  * standard data types (like `NSDictionary` / `NSArray` on iOS)

# Reusable data

We assume that there is a _limited_ number of pronouns and identities - that is, there may always be new ones that are added to the list, but there would be much more individual persons than there are pronouns and identities.

So we treat a pronoun like `it` as a general concept that any number of persons may use to identify with.

Though it might take several hundred bytes to define all possible usages of `it`, the pronoun can be referenced by the two-character string `it` given the context of english language, or the five-characer string `en/it` wihtout that context.

# Service architexture

For the purpose of this meeting, we assume a service that returns machine readably content at the URL `http://gendentity.io` and stores general data about pronouns and gender identites, as well as personal identification of specific users, whith email addresses used as primary key. In this way, it combines the purpose of [Gravatar](https://en.gravatar.com/) and [Pronoun Island](http://pronoun.is/).

In practice, there needs to be a discussion about privacy and security issues with such a service, but this is out of scope now-.

# Specification by example

We tried to write down some data, using JSON representation as a tradeof between human readability and machine readability. We made up / changed the structure on the fly as we were filling in details. This is very preliminary.

## Personal data

URL: `http://gendentity.io/json?mail=DieLenaMaria@gmail.com`


```
{
    "legalgender" : {
        "de":{
            "salutation":"female",
            "civilstatus:"male",
            "socialinsurance":"female"
        }
    },
    "selfidentifiedgender" : {
        "de" : ["Frau","Person","Femme","Transfrau"],
        "en" : ["woman","transwoman"]
    },
    "pronouns" : {
        "de":["sie"],
        "en":["she","they"],
        "it":[]
    }
}
```


## Pronoun list for given Language

URL: `http://gendentity.io/pronouns/en`

```
{
    "structure":{...},
    "pronouns":["she","he","it","they",""]
}
```

## Specific pronouns


### EXAMPLE: en-she

URL: `http://gendentity.io/pronouns/en/she`

```
{
    "subject-pronoun":"she",
    "object-pronoun":"her",
    "possessive-determiner":"her",
    "possessive-pronoun":"hers",
    "reflexive":"herself"
}
```

### EXAMPLE: de-xier 

URL: `http://gendentity.io/pronouns/de/xier`

Modeled after [Anna Hegers Pronoun Post (German)](https://annaheger.wordpress.com/pronomen/transkription/)

```
{
    "personalpronomen":{
    	"nominativ":"xier", 
    	"genitiv":"xies", 
    	"dativ":"xiem", 
    	"akkusativ":"xien"
    }
    "possesivpronomen": {
         "prefix":"xies",
         "postfix": {
                "nominativ":"er",
                "genitiv":"es",
                "dativ":"em",
                "akkusativ":"en"
         }
    },
    "relativprononem":"dier",
    "article":{
            "nominativ":"dier",
            "genitiv":"dies",
            "dativ":"diem",
            "akkusativ":"dien"
    }
}
```

***

_From here on, the notes are less structured, and need more context and cleanup._

***

## Things a developer might want to request from the API
 * legal gender code for payment processing
 * salutation for user: "Hello, ???"

# pronoun interpolation into sentences: "Cameron updated ??? account"

Easy if there's just one pronoun and it has just one parameter:

```
inperpolatePronouns("Click here to like [possessive-determiner] photo", user.genderForLanguage("en"))
```

If there are (or can be) multiple parameters and multiple pronouns in a sentence, and if we suppurt multiple langugages, and the order of pronouns might change... well...

## Example: $user1 likes $user2's photos

```
"$user1 likes $users2's photo"
"$user1 sagt, dass [personalpronomen-dativ:$user1] $user2's Foto gefällt."

user1 = {er, singular}
user2 = {xier, singular}
photo = {es, numberOfPhotos}
"$user1 sagt zu $user2, dass [personalpronomen-dativ:$user1] [possesivpronomen:$user2,$photo] [accusative??:$photo] gefällt."
```

We might have a look at how the [i18next internationalization framework](http://i18next.com/) handles plurals, context and variable replacement and handle gender in a similar way.

* self-identified gender for statistics
* out of scope for now: linguistic gender agreement (e.g. gender of adjective modifying the user's name)

## Other needs
* some sort of migration path for old databases