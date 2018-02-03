```yaml
name: Classics
type: major
revision: 2011-12
result: Language & Classics & Ancient History

Language:
    Latin:
        filter: 
            # only courses from (
            #     LATIN 111, 112, 231, 235, 252,
            #           370, 371, 372, 373, 374, 375, 377
            # )
            mode: courses
            list: [
                LATIN 111, LATIN 112, LATIN 231, LATIN 235, LATIN 252, 
                LATIN 370, LATIN 371, LATIN 372, LATIN 373, LATIN 374, LATIN 375, LATIN 377,
            ]

    Greek:
        filter: 
            # only courses from (
            #     GREEK 111, 112, 231, 253,
            #           370, 372, 373, 374, 375
            # )
            mode: courses
            list: [
                GREEK 111, GREEK 112, GREEK 231, GREEK 253,
                GREEK 370, GREEK 372, GREEK 373, GREEK 374, GREEK 375
            ]

    result:
        # one of (
        #     six credits from Latin & three credits from Greek,
        #     six credits from Greek & three credits from Latin
        # )
        mode: of
        minimum: 1
        possibilities:
            - mode: or
              list:
                - mode: and
                  list:
                    - mode: from
                      what: credits
                      minimum: 6
                      reference: Language/Latin
                    - mode: from
                      what: credits
                      minimum: 3
                      reference: Language/Greek
                - mode: and
                  list:
                    - mode: from
                      what: credits
                      minimum: 6
                      reference: Language/Greek
                    - mode: from
                      what: credits
                      minimum: 3
                      reference: Language/Latin

Classics:
    # one of (
    #     CLASS 121, 123, 126, 129, 241,
    #           243, 244, 251, 253, 396
    #     )
    mode: courses
    list: [
        CLASS 121, CLASS 123, CLASS 126, CLASS 129, CLASS 241,
        CLASS 243, CLASS 244, CLASS 251, CLASS 253, CLASS 396
    ]

Ancient History:
    # todo: find out what courses are considered "ancient history"
    # one of (CLASS 111)
    mode: courses
    list: [
        CLASS 111,
    ]
```