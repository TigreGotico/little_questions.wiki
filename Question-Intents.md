Welcome to the little_questions wiki!

The first thing to do is infer a generic intent to determine the kind of question being asked

Available intents are

> `['example', 'relate_time_and_thing', 'confirm_location', 'select_option', 'step_by_step', 'query_past_action', 'distance', 'age', 'describe_attribute', 'confirm', 'query_action', 'explanation', 'retrieve_information', 'causal_attribute', 'relate_time_and_place', 'quantity', 'responsible_entity', 'duration', 'place', 'defend', 'common_attributes', 'relate_to_entity', 'hability_check', 'relate_place_and_thing', 'relate_attributes', 'property_check', 'advice', 'time', 'unique_attributes', 'assign_entity']`

Here is sample output for intent classification

> ``Q: what is nebraska 's most valuable resource ?``

> ``Intent: retrieve_information``
> ``{'Question': "what is nebraska's most valuable resource",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': "nebraska's most valuable resource"}``
> ``___``
> ``Q: who led the opposition when konrad adenauer was chancellor in germany ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who led the opposition when konrad adenauer was chancellor in '``
>              ``'germany',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'led the oppositi',``
>  ``'thing': 'when konrad adenauer was chancellor in germany'}``
> ``___``
> ``Q: are these drip pans dishwasher safe ?``

> ``Intent: confirm``
> ``{'Question': 'are these drip pans dishwasher safe',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'drip pans dishwasher safe'}``
> ``___``
> ``Q: when was hurricane hugo ?``

> ``Intent: time``
> ``{'Question': 'when was hurricane hugo',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'hurricane hugo'}``
> ``___``
> ``Q: what 's the american dollar equivalent for 8 pounds in the u.k. ?``

> ``Intent: describe_attribute``
> ``{'Question': "what's the american dollar equivalent for 8 pounds in the u.k.",``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 's the american dollar equivalent',``
>  ``'thing': '8 pounds in the u.k'}``
> ``___``
> ``Q: does this test forlead ?``

> ``Intent: confirm``
> ``{'Question': 'does this test forlead',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'test forlead'}``
> ``___``
> ``Q: what do you call a group of geese ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what do you call a group of geese',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'you call a group',``
>  ``'thing': 'geese'}``
> ``___``
> ``Q: do they come in different sizes ?``

> ``Intent: confirm``
> ``{'Question': 'do they come in different sizes',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'come in different sizes'}``
> ``___``
> ``Q: who was credited with saying : `` i never met a man i did n't like '' ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who was credited with saying :  i never met a man i did n't "``
>              ``"like''",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was credited',``
>  ``'thing': "saying :  i never met a man i did n't like"}``
> ``___``
> ``Q: whom did the chicago bulls beat in the 1993 championship ?``

> ``Intent: responsible_entity``
> ``{'Question': 'whom did the chicago bulls beat in the 1993 championship',``
>  ``'QuestionIntent': 'responsible_entity',``
>  ``'thing': 'did the chicago bulls beat in the 1993 championship'}``
> ``___``
> ``Q: what is `` the bear of beers '' ?``

> ``Intent: describe_attribute``
> ``{'Question': "what is  the bear of beers''",``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the bear',``
>  ``'thing': 'beers'}``
> ``___``
> ``Q: how can you contact play producers and promoters on-line ?``

> ``Intent: step_by_step``
> ``{'Question': 'how can you contact play producers and promoters on-line',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'contact play producers and promoters on-line'}``
> ``___``
> ``Q: what is color ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is color',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'color'}``
> ``___``
> ``Q: what city boasts penn 's landing , on the banks of the delaware river ?``

> ``Intent: place``
> ``{'Question': "what city boasts penn's landing  on the banks of the delaware "``
>              ``'river',``
>  ``'QuestionIntent': 'place',``
>  ``'property': 'river',``
>  ``'thing': "boasts penn's landing  on the banks of the delaw"}``
> ``___``
> ``Q: what countries have the largest areas of forest ?``

> ``Intent: relate_attributes``
> ``{'Question': 'what countries have the largest areas of forest',``
>  ``'QuestionIntent': 'relate_attributes',``
>  ``'property': 'forest',``
>  ``'thing': 'countries have the largest areas'}``
> ``___``
> ``Q: what is eagle 's syndrome styloid process ?``

> ``Intent: retrieve_information``
> ``{'Question': "what is eagle's syndrome styloid process",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': "eagle's syndrome styloid process"}``
> ``___``
> ``Q: what does the name shawn mean ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what does the name shawn mean',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the name shawn mean'}``
> ``___``
> ``Q: what `` magic '' does mandrake employ ?``

> ``Intent: describe_attribute``
> ``{'Question': "what  magic'' does mandrake employ",``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'magic',``
>  ``'thing': 'mandrake employ'}``
> ``___``
> ``Q: will this keep pour-over coffee carafe contents warmed atop a gas range flame ?``

> ``Intent: confirm``
> ``{'Question': 'will this keep pour-over coffee carafe contents warmed atop a '``
>              ``'gas range flame',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'keep pour-over coffee carafe contents warmed atop a gas range '``
>               ``'flame'}``
> ``___``
> ``Q: where is the loop ?``

> ``Intent: place``
> ``{'Question': 'where is the loop',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'the loop'}``
> ``___``
> ``Q: what card game has variations called canfield , klondike and spider ?``

> ``Intent: select_option``
> ``{'Question': 'what card game has variations called canfield  klondike and '``
>              ``'spider',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'card game',``
>  ``'property': 'variations called canfield  klondike and spider'}``
> ``___``
> ``Q: when is president nixon 's birthday ?``

> ``Intent: time``
> ``{'Question': "when is president nixon's birthday",``
>  ``'QuestionIntent': 'time',``
>  ``'thing': "president nixon's birthday"}``
> ``___``
> ``Q: what was mao 's second name ?``

> ``Intent: retrieve_information``
> ``{'Question': "what was mao's second name",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': "mao's second name"}``
> ``___``
> ``Q: what auto race was wilbur reed the first to win three times ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what auto race was wilbur reed the first to win three times',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'three times',``
>  ``'thing': 'auto race was wilbur reed the first to w'}``
> ``___``
> ``Q: what was the top box office movie in april 1998 ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what was the top box office movie in april 1998',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'april 1998',``
>  ``'thing': 'was the top box office movie'}``
> ``___``
> ``Q: what city is the setting for puccini 's opera la boheme ?``

> ``Intent: place``
> ``{'Question': "what city is the setting for puccini's opera la boheme",``
>  ``'QuestionIntent': 'place',``
>  ``'thing': "the setting for puccini's opera la boheme"}``
> ``___``
> ``Q: does this filter work on all style 8 ?``

> ``Intent: confirm``
> ``{'Question': 'does this filter work on all style 8',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'filter work on all style 8'}``
> ``___``
> ``Q: what color were their horses ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what color were their horses',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'color',``
>  ``'thing': 'their horses'}``
> ``___``
> ``Q: how successful is arometherapy ?``

> ``Intent: describe_attribute``
> ``{'Question': 'how successful is arometherapy',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'successful',``
>  ``'thing': 'arometherapy'}``
> ``___``
> ``Q: where did sarge steel get his metal hand ?``

> ``Intent: place``
> ``{'Question': 'where did sarge steel get his metal hand',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'sarge steel get his metal hand'}``
> ``___``
> ``Q: where is tornado alley ?``

> ``Intent: place``
> ``{'Question': 'where is tornado alley',``
>  ``'QuestionIntent': 'place',``
>  ``'property': 'alley',``
>  ``'thing': 'is torna'}``
> ``___``
> ``Q: what is the longest word in the english language ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what is the longest word in the english language',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'the english language',``
>  ``'thing': 'is the longest word'}``
> ``___``
> ``Q: who was israel 's first prime minister ?``

> ``Intent: assign_entity``
> ``{'Question': "who was israel's first prime minister",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': "was israel's first prime minister"}``
> ``___``
> ``Q: which japanese car maker had its biggest percentage of sale in the domestic market ?``

> ``Intent: select_option``
> ``{'Question': 'which japanese car maker had its biggest percentage of sale in '``
>              ``'the domestic market',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'japanese car maker had its biggest percentage of sale in the '``
>            ``'domestic market'}``
> ``___``
> ``Q: what dictator has the nickname `` el maximo '' ?``

> ``Intent: select_option``
> ``{'Question': "what dictator has the nickname  el maximo''",``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'dictator',``
>  ``'property': 'the nickname  el maximo'}``
> ``___``
> ``Q: what are the 7 articles of the constitution ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what are the 7 articles of the constitution',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the 7 articles',``
>  ``'thing': 'the constitution'}``
> ``___``
> ``Q: how do you say i love you in spanish ?``

> ``Intent: step_by_step``
> ``{'Question': 'how do you say i love you in spanish',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'you say love you spanish'}``
> ``___``
> ``Q: who is the sexiest women in the world ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is the sexiest women in the world',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is the sexiest women',``
>  ``'thing': 'the world'}``
> ``___``
> ``Q: when does the average teenager first have intercourse ?``

> ``Intent: time``
> ``{'Question': 'when does the average teenager first have intercourse',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the average teenager first have intercourse'}``
> ``___``
> ``Q: how many people are there in the world ?``

> ``Intent: quantity``
> ``{'Question': 'how many people are there in the world',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'people are there in the world'}``
> ``___``
> ``Q: does this fit ed11 600 device ?``

> ``Intent: confirm``
> ``{'Question': 'does this fit ed11 600 device',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'fit ed11 600 device'}``
> ``___``
> ``Q: who plays shortstop for charlie brown 's baseball team ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who plays shortstop for charlie brown's baseball team",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'plays shortstop',``
>  ``'thing': "charlie brown's baseball team"}``
> ``___``
> ``Q: what first name was nipsy russell given at birth ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what first name was nipsy russell given at birth',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'birth',``
>  ``'thing': 'first name was nipsy russell given'}``
> ``___``
> ``Q: what is an example of an actual case of using the fourteenth amendment ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is an example of an actual case of using the fourteenth '``
>              ``'amendment',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'an example',``
>  ``'thing': 'an actual case of using the fourteenth amendment'}``
> ``___``
> ``Q: who is the president of the spanish government ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is the president of the spanish government',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is the president',``
>  ``'thing': 'the spanish government'}``
> ``___``
> ``Q: what is the smallest country in africa ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what is the smallest country in africa',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'africa',``
>  ``'thing': 'is the smallest country'}``
> ``___``
> ``Q: who did richard nixon tender his resignation to ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who did richard nixon tender his resignation to',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'did richard nix',``
>  ``'thing': 'tender his resignation to'}``
> ``___``
> ``Q: who is the fastest swimmer in the world ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is the fastest swimmer in the world',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is the fastest swimmer',``
>  ``'thing': 'the world'}``
> ``___``
> ``Q: what is the motto for the state of maryland ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the motto for the state of maryland',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the motto for the state',``
>  ``'thing': 'maryland'}``
> ``___``
> ``Q: what 's the only color johnny cash wears on stage ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': "what's the only color johnny cash wears on stage",``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'stage',``
>  ``'thing': 's the only color johnny cash wears'}``
> ``___``
> ``Q: what is the acreage of the chappellet vineyard ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the acreage of the chappellet vineyard',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the acreage',``
>  ``'thing': 'the chappellet vineyard'}``
> ``___``
> ``Q: where on the internet can i get information about the fifth amendment on the american bill of rights ?``

> ``Intent: place``
> ``{'Question': 'where on the internet can i get information about the fifth '``
>              ``'amendment on the american bill of rights',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'on the internet can i get information about the fifth amendment on '``
>           ``'the american bill of rights'}``
> ``___``
> ``Q: what century does captain video live in ?``

> ``Intent: time``
> ``{'Question': 'what century does captain video live in',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'captain video live in'}``
> ``___``
> ``Q: does this freezer automatically defrost ?``

> ``Intent: confirm``
> ``{'Question': 'does this freezer automatically defrost',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'freezer automatically defrost'}``
> ``___``
> ``Q: when were camcorders introduced in malaysia ?``

> ``Intent: time``
> ``{'Question': 'when were camcorders introduced in malaysia',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'camcorders introduced in malaysia'}``
> ``___``
> ``Q: give examples of animals?``

> ``Intent: example``
> ``{'Question': 'give examples of animals',``
>  ``'QuestionIntent': 'example',``
>  ``'thing': 'animals'}``
> ``___``
> ``Q: what 's the tallest piece on a chessboard ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': "what's the tallest piece on a chessboard",``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'a chessboard',``
>  ``'thing': 's the tallest piece'}``
> ``___``
> ``Q: what indian tribe is f troop perpetually doing battle with ?``

> ``Intent: select_option``
> ``{'Question': 'what indian tribe is f troop perpetually doing battle with',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'indian tribe',``
>  ``'property': 'f troop perpetually doing battle with'}``
> ``___``
> ``Q: what is bombay duck ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is bombay duck',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'bombay duck'}``
> ``___``
> ``Q: what two countries share the khyber pass ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what two countries share the khyber pass',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'two countries share the khyber pass'}``
> ``___``
> ``Q: who is the nebbish that is marvel 's official mascot ?``

> ``Intent: assign_entity``
> ``{'Question': "who is the nebbish that is marvel's official mascot",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': "is the nebbish that is marvel's official mascot"}``
> ``___``
> ``Q: when were the olympic games in which nadia comaneci became popular played ?``

> ``Intent: time``
> ``{'Question': 'when were the olympic games in which nadia comaneci became '``
>              ``'popular played',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the olympic games in which nadia comaneci became popular played'}``
> ``___``
> ``Q: what does the word camaro mean , from the gm car the camaro ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what does the word camaro mean  from the gm car the camaro',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'the gm car the camaro',``
>  ``'thing': 'does the word camaro mean'}``
> ``___``
> ``Q: do you have replacement knobs for hotpoint stove ?``

> ``Intent: property_check``
> ``{'Question': 'do you have replacement knobs for hotpoint stove',``
>  ``'QuestionIntent': 'property_check',``
>  ``'property': 'replacement knobs for hotpoint stove'}``
> ``___``
> ``Q: who was ezra taft benson ?``

> ``Intent: assign_entity``
> ``{'Question': 'who was ezra taft benson',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'was ezra taft benson'}``
> ``___``
> ``Q: who declared : `` i am down on whores and i shan 't stop ripping them '' ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who declared :  i am down on whores and i shan't stop ripping "``
>              ``"them''",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'declared :  i am down',``
>  ``'thing': "whores and i shan't stop ripping them"}``
> ``___``
> ``Q: what russian composer 's prelude in c sharp minor brought him fame and fortune ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': "what russian composer's prelude in c sharp minor brought him "``
>              ``'fame and fortune',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'c sharp minor brought him fame and fortune',``
>  ``'thing': "russian composer's prelude"}``
> ``___``
> ``Q: who was garrett morgan married to ?``

> ``Intent: assign_entity``
> ``{'Question': 'who was garrett morgan married to',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'was garrett morgan married to'}``
> ``___``
> ``Q: how you can raise your iq ?``

> ``Intent: step_by_step``
> ``{'Question': 'how you can raise your iq',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'raise iq'}``
> ``___``
> ``Q: who gave abbie hoffman his first dose of lsd ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who gave abbie hoffman his first dose of lsd',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'gave abbie hoffman his first dose',``
>  ``'thing': 'lsd'}``
> ``___``
> ``Q: what film did lee marvin win the 1965 best actor oscar for ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what film did lee marvin win the 1965 best actor oscar for',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'film',``
>  ``'thing': 'lee marvin win the 1965 best actor oscar for'}``
> ``___``
> ``Q: what 's the term for a young fox ?``

> ``Intent: describe_attribute``
> ``{'Question': "what's the term for a young fox",``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 's the term',``
>  ``'thing': 'a young fox'}``
> ``___``
> ``Q: does this protect from chemicals ?``

> ``Intent: confirm``
> ``{'Question': 'does this protect from chemicals',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'protect from chemicals'}``
> ``___``
> ``Q: what country 's capital is tirana ?``

> ``Intent: place``
> ``{'Question': "what country's capital is tirana",``
>  ``'QuestionIntent': 'place',``
>  ``'property': 'tirana',``
>  ``'thing': 's capital'}``
> ``___``
> ``Q: what is the definition of low island ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the definition of low island',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the definition',``
>  ``'thing': 'low island'}``
> ``___``
> ``Q: who claimed he killed 4 , 280 buffalo as food for the crew building the kansas pacific railway ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who claimed he killed 4  280 buffalo as food for the crew '``
>              ``'building the kansas pacific railway',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'claimed he killed 4  280 buffalo as food',``
>  ``'thing': 'the crew building the kansas pacific railway'}``
> ``___``
> ``Q: how many people did randy craft kill ?``

> ``Intent: quantity``
> ``{'Question': 'how many people did randy craft kill',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'people did randy craft kill'}``
> ``___``
> ``Q: what spy novelist served as moscow correspondent for reuter and the times of london ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what spy novelist served as moscow correspondent for reuter and '``
>              ``'the times of london',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'spy novelist served',``
>  ``'thing': 'moscow correspondent for reuter and the times of london'}``
> ``___``
> ``Q: what was michelangelo 's last name ?``

> ``Intent: retrieve_information``
> ``{'Question': "what was michelangelo's last name",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': "michelangelo's last name"}``
> ``___``
> ``Q: what is the origin of the word , magic ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the origin of the word  magic',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the origin',``
>  ``'thing': 'the word  magic'}``
> ``___``
> ``Q: who wrote brave new world ?``

> ``Intent: assign_entity``
> ``{'Question': 'who wrote brave new world',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'wrote brave new world'}``
> ``___``
> ``Q: when was dick clark born ?``

> ``Intent: time``
> ``{'Question': 'when was dick clark born',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'dick clark born'}``
> ``___``
> ``Q: what is the speed of the mississippi river ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the speed of the mississippi river',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the speed',``
>  ``'thing': 'the mississippi river'}``
> ``___``
> ``Q: how do you ask a total stranger out on a date ?``

> ``Intent: step_by_step``
> ``{'Question': 'how do you ask a total stranger out on a date',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'you ask total stranger out on date'}``
> ``___``
> ``Q: who created big ben ?``

> ``Intent: assign_entity``
> ``{'Question': 'who created big ben',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'created big ben'}``
> ``___``
> ``Q: what is the best way to remove wallpaper ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is the best way to remove wallpaper',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the best way to remove wallpaper'}``
> ``___``
> ``Q: when did nixon die ?``

> ``Intent: time``
> ``{'Question': 'when did nixon die',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'nixon die'}``
> ``___``
> ``Q: what video game hero do some of his fans call chomper ?``

> ``Intent: relate_attributes``
> ``{'Question': 'what video game hero do some of his fans call chomper',``
>  ``'QuestionIntent': 'relate_attributes',``
>  ``'property': 'his fans call chomper',``
>  ``'thing': 'video game hero do some'}``
> ``___``
> ``Q: who headed hitler 's infamous gestapo ?``

> ``Intent: assign_entity``
> ``{'Question': "who headed hitler's infamous gestapo",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': "headed hitler's infamous gestapo"}``
> ``___``
> ``Q: what boris pasternak book sold 5 , 0 copies to become the fiction best-seller of 1958 ?``

> ``Intent: select_option``
> ``{'Question': 'what boris pasternak book sold 5  0 copies to become the fiction '``
>              ``'best-seller of 1958',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'bor',``
>  ``'property': 'pasternak book sold 5  0 copies to become the fiction '``
>              ``'best-seller of 1958'}``
> ``___``
> ``Q: what time is it right now ?``

> ``Intent: time``
> ``{'Question': 'what time is it right now',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'it right now'}``
> ``___``
> ``Q: who took over as conductor of the boston pops after arthur fiedler 's long reign ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who took over as conductor of the boston pops after arthur '``
>              ``"fiedler's long reign",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'took over as conductor',``
>  ``'thing': "the boston pops after arthur fiedler's long reign"}``
> ``___``
> ``Q: what did brontosauruses eat ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what did brontosauruses eat',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'brontosauruses eat'}``
> ``___``
> ``Q: how did shipyard inspector james j. kilroy designate equipment as being satisfactory ?``

> ``Intent: explanation``
> ``{'Question': 'how did shipyard inspector james j. kilroy designate equipment '``
>              ``'as being satisfactory',``
>  ``'QuestionIntent': 'explanation',``
>  ``'statement': 'shipyard inspector james j. kilroy designate equipment as being '``
>               ``'satisfactory'}``
> ``___``
> ``Q: who was the first governor of west virginia ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the first governor of west virginia',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the first governor',``
>  ``'thing': 'west virginia'}``
> ``___``
> ``Q: what organization was founded by the rev. jerry falwell ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what organization was founded by the rev. jerry falwell',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'was founded by the rev. jerry falwell',``
>  ``'thing': 'organizati'}``
> ``___``
> ``Q: what is stefan edberg 's native country ?``

> ``Intent: retrieve_information``
> ``{'Question': "what is stefan edberg's native country",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': "stefan edberg's native country"}``
> ``___``
> ``Q: which way do you turn your bic to increase the flame - clockwise or counterclockwise ?``

> ``Intent: select_option``
> ``{'Question': 'which way do you turn your bic to increase the flame - clockwise '``
>              ``'or counterclockwise',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'way do you turn your bic to increase the flame - clockwise or '``
>            ``'counterclockwise'}``
> ``___``
> ``Q: who portrayed portly criminologist carl hyatt on checkmate ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who portrayed portly criminologist carl hyatt on checkmate',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'portrayed portly criminologist carl hyatt',``
>  ``'thing': 'checkmate'}``
> ``___``
> ``Q: who owns the st. louis rams ?``

> ``Intent: assign_entity``
> ``{'Question': 'who owns the st. louis rams',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'owns the st. louis rams'}``
> ``___``
> ``Q: how many times has `` louie , louie '' been recorded ?``

> ``Intent: quantity``
> ``{'Question': "how many times has  louie  louie'' been recorded",``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': "times has  louie  louie'' been recorded"}``
> ``___``
> ``Q: why is the grass green ?``

> ``Intent: explanation``
> ``{'Question': 'why is the grass green',``
>  ``'QuestionIntent': 'explanation',``
>  ``'statement': 'the grass green'}``
> ``___``
> ``Q: what is a certified nurse midwife ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is a certified nurse midwife',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'a certified nurse midwife'}``
> ``___``
> ``Q: where do the adventures of `` the swiss family robinson '' take place ?``

> ``Intent: place``
> ``{'Question': "where do the adventures of  the swiss family robinson'' take "``
>              ``'place',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': "the adventures of  the swiss family robinson'' take place"}``
> ``___``
> ``Q: who reports the weather on the `` good morning america '' television show ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who reports the weather on the  good morning america'' "``
>              ``'television show',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'reports the weather',``
>  ``'thing': "the  good morning america'' television show"}``
> ``___``
> ``Q: how is silk screening done ?``

> ``Intent: step_by_step``
> ``{'Question': 'how is silk screening done',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'silk screening done'}``
> ``___``
> ``Q: which soft drink does madonna advertise for ?``

> ``Intent: select_option``
> ``{'Question': 'which soft drink does madonna advertise for',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'soft drink does madonna advertise for'}``
> ``___``
> ``Q: what films featured the character popeye doyle ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what films featured the character popeye doyle',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'films featured the character popeye doyle'}``
> ``___``
> ``Q: how many layers of yellow paint is a faber mongol pencil lucky enough to be sprayed with ?``

> ``Intent: quantity``
> ``{'Question': 'how many layers of yellow paint is a faber mongol pencil lucky '``
>              ``'enough to be sprayed with',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'layers of yellow paint is a faber mongol pencil lucky enough to be '``
>           ``'sprayed with'}``
> ``___``
> ``Q: what species is a colt ?``

> ``Intent: select_option``
> ``{'Question': 'what species is a colt',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'species',``
>  ``'property': 'a colt'}``
> ``___``
> ``Q: who first broke the sound barrier ?``

> ``Intent: assign_entity``
> ``{'Question': 'who first broke the sound barrier',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'first broke the sound barrier'}``
> ``___``
> ``Q: whose dog is this?``

> ``Intent: responsible_entity``
> ``{'Question': 'whose dog is this',``
>  ``'QuestionIntent': 'responsible_entity',``
>  ``'thing': 'dog is this'}``
> ``___``
> ``Q: who has won the most super bowls ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who has won the most super bowls',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'has w',``
>  ``'thing': 'the most super bowls'}``
> ``___``
> ``Q: what was connecticut 's first constitution called ?``

> ``Intent: retrieve_information``
> ``{'Question': "what was connecticut's first constitution called",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': "connecticut's first constitution called"}``
> ``___``
> ``Q: does it test coliform/ e. coli ??``

> ``Intent: confirm``
> ``{'Question': 'does it test coliform/ e. coli',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'test coliform/ e. coli'}``
> ``___``
> ``Q: when did the berlin wall go up ?``

> ``Intent: time``
> ``{'Question': 'when did the berlin wall go up',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the berlin wall go up'}``
> ``___``
> ``Q: how many degrees cooler is the inside of a cucumber than the air outside ?``

> ``Intent: quantity``
> ``{'Question': 'how many degrees cooler is the inside of a cucumber than the air '``
>              ``'outside',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'degrees cooler is the inside of a cucumber than the air outside'}``
> ``___``
> ``Q: what 's the name of a golf course in myrtle beach ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': "what's the name of a golf course in myrtle beach",``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'myrtle beach',``
>  ``'thing': 's the name of a golf course'}``
> ``___``
> ``Q: what soft drink would provide me with the biggest intake of caffeine ?``

> ``Intent: relate_attributes``
> ``{'Question': 'what soft drink would provide me with the biggest intake of '``
>              ``'caffeine',``
>  ``'QuestionIntent': 'relate_attributes',``
>  ``'property': 'caffeine',``
>  ``'thing': 'soft drink would provide me with the biggest intake'}``
> ``___``
> ``Q: what is bill gates of microsoft e-mail address ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is bill gates of microsoft e-mail address',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'bill gates',``
>  ``'thing': 'microsoft e-mail address'}``
> ``___``
> ``Q: when was franklin d. roosevelt stricken with polio ?``

> ``Intent: time``
> ``{'Question': 'when was franklin d. roosevelt stricken with polio',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'franklin d. roosevelt stricken with polio'}``
> ``___``
> ``Q: who murdered leno and rosemary labianca on august 1``

> ``Intent: relate_to_entity``
> ``{'Question': 'who murdered leno and rosemary labianca on august 1',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'murdered leno and rosemary labianca',``
>  ``'thing': 'august 1'}``
> ``___``
> ``Q: what is measured in curies ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what is measured in curies',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'curies',``
>  ``'thing': 'is measured'}``
> ``___``
> ``Q: who claims to have the greatest show on earth ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who claims to have the greatest show on earth',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'claims',``
>  ``'thing': 'have the greatest show on earth'}``
> ``___``
> ``Q: what color are tennis balls ?``

> ``Intent: select_option``
> ``{'Question': 'what color are tennis balls',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'color are tenn',``
>  ``'property': 'balls'}``
> ``___``
> ``Q: what product does `` mrs. olsen '' promote ?``

> ``Intent: describe_attribute``
> ``{'Question': "what product does  mrs. olsen'' promote",``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'product',``
>  ``'thing': "mrs. olsen'' promote"}``
> ``___``
> ``Q: what is the full form of .com ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the full form of .com',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the full form',``
>  ``'thing': 'com'}``
> ``___``
> ``Q: who is the voice of miss piggy ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is the voice of miss piggy',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is the voice',``
>  ``'thing': 'miss piggy'}``
> ``___``
> ``Q: where can i find a review of nightmare on elm street in a film journal ?``

> ``Intent: place``
> ``{'Question': 'where can i find a review of nightmare on elm street in a film '``
>              ``'journal',``
>  ``'QuestionIntent': 'place',``
>  ``'property': 'on elm street in a film journal',``
>  ``'thing': 'can i find a review of nightm'}``
> ``___``
> ``Q: where can stocks be traded on-line ?``

> ``Intent: place``
> ``{'Question': 'where can stocks be traded on-line',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'can stocks be traded on-line'}``
> ``___``
> ``Q: who is considered the first lady of the american stage ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is considered the first lady of the american stage',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is considered the first lady',``
>  ``'thing': 'the american stage'}``
> ``___``
> ``Q: who wrote ` the pines of rome ' ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who wrote  the pines of rome'",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'wrote  the pines',``
>  ``'thing': 'rome'}``
> ``___``
> ``Q: what is the origin of the name ` scarlett ' ?``

> ``Intent: describe_attribute``
> ``{'Question': "what is the origin of the name  scarlett'",``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the origin',``
>  ``'thing': 'the name  scarlett'}``
> ``___``
> ``Q: what is viscosity ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is viscosity',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'viscosity'}``
> ``___``
> ``Q: what kind of sport is often associated with hooligans ?``

> ``Intent: select_option``
> ``{'Question': 'what kind of sport is often associated with hooligans',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'kind of sport',``
>  ``'property': 'often associated with hooligans'}``
> ``___``
> ``Q: when the tutankhamun exhibit was on display in the u.s. , what moving company transported it ?``

> ``Intent: relate_time_and_thing``
> ``{'Question': 'when the tutankhamun exhibit was on display in the u.s.  what '``
>              ``'moving company transported it',``
>  ``'QuestionIntent': 'relate_time_and_thing',``
>  ``'thing': 'moving company transported it',``
>  ``'time': 'the tutankhamun exhibit was on display in the u.s'}``
> ``___``
> ``Q: who recorded the 1957 hit tammy ?``

> ``Intent: assign_entity``
> ``{'Question': 'who recorded the 1957 hit tammy',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'recorded the 1957 hit tammy'}``
> ``___``
> ``Q: what former major-league left-handed baseball pitcher was known as `` space man '' ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what former major-league left-handed baseball pitcher was known '``
>              ``"as  space man''",``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'former major-league left-handed baseball pitcher w',``
>  ``'thing': 'known as  space man'}``
> ``___``
> ``Q: what rum is so `` mixable '' it is a one-brand bar ?``

> ``Intent: select_option``
> ``{'Question': "what rum is so  mixable'' it is a one-brand bar",``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'rum',``
>  ``'property': "so  mixable'' it is a one-brand bar"}``
> ``___``
> ``Q: what american league baseball team 's worst finish between 1926 and 1964 was fourth ?``

> ``Intent: describe_attribute``
> ``{'Question': "what american league baseball team's worst finish between 1926 "``
>              ``'and 1964 was fourth',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': "american league baseball team's worst finish between 1926 and "``
>              ``'1964 w',``
>  ``'thing': 'fourth'}``
> ``___``
> ``Q: what city was president william mckinley shot in ?``

> ``Intent: place``
> ``{'Question': 'what city was president william mckinley shot in',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'president william mckinley shot in'}``
> ``___``
> ``Q: what u.s. city is the queen of the pacific ?``

> ``Intent: select_option``
> ``{'Question': 'what u.s. city is the queen of the pacific',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'u.s. city',``
>  ``'property': 'the queen of the pacific'}``
> ``___``
> ``Q: what kind of animal is babar ?``

> ``Intent: select_option``
> ``{'Question': 'what kind of animal is babar',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'kind of animal',``
>  ``'property': 'babar'}``
> ``___``
> ``Q: who said of super bowl iii in 1969 : `` we 'll win- i guarantee it '' ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who said of super bowl iii in 1969 :  we'll win- i guarantee "``
>              ``"it''",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'said',``
>  ``'thing': "super bowl iii in 1969 :  we'll win- i guarantee it"}``
> ``___``
> ``Q: how can your school march in the macy 's thanksgiving parade ?``

> ``Intent: step_by_step``
> ``{'Question': "how can your school march in the macy's thanksgiving parade",``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': "school march macy's thanksgiving parade"}``
> ``___``
> ``Q: in what u.s. state was the first woman governor elected ?``

> ``Intent: select_option``
> ``{'Question': 'in what u.s. state was the first woman governor elected',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'u.s. state was the first woman governor elected'}``
> ``___``
> ``Q: can an extended warranty be purchased for this product ?``

> ``Intent: hability_check``
> ``{'Question': 'can an extended warranty be purchased for this product',``
>  ``'QuestionIntent': 'hability_check',``
>  ``'hability': 'purchased for this product',``
>  ``'thing': 'an extended warranty'}``
> ``___``
> ``Q: how much snow equals an inch of rain ?``

> ``Intent: quantity``
> ``{'Question': 'how much snow equals an inch of rain',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'snow equals an inch of rain'}``
> ``___``
> ``Q: who was made the first honorary citizen of the u.s. ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was made the first honorary citizen of the u.s.',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was made the first honorary citizen',``
>  ``'thing': 'the u.s'}``
> ``___``
> ``Q: who does data collection in tourism ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who does data collection in tourism',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'does data collecti',``
>  ``'thing': 'in tourism'}``
> ``___``
> ``Q: how many calories are there in a big mac ?``

> ``Intent: quantity``
> ``{'Question': 'how many calories are there in a big mac',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'calories are there in a big mac'}``
> ``___``
> ``Q: what is the wingspan of a condor ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the wingspan of a condor',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the wingspan',``
>  ``'thing': 'a condor'}``
> ``___``
> ``Q: who is nicolo paganini ?``

> ``Intent: assign_entity``
> ``{'Question': 'who is nicolo paganini',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'is nicolo paganini'}``
> ``___``
> ``Q: who invented the fax machine ?``

> ``Intent: assign_entity``
> ``{'Question': 'who invented the fax machine',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'invented the fax machine'}``
> ``___``
> ``Q: who was the charlie perfume woman ?``

> ``Intent: assign_entity``
> ``{'Question': 'who was the charlie perfume woman',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'was the charlie perfume woman'}``
> ``___``
> ``Q: what does `` intractable plantar keratoma '' mean ?``

> ``Intent: retrieve_information``
> ``{'Question': "what does  intractable plantar keratoma'' mean",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': "intractable plantar keratoma'' mean"}``
> ``___``
> ``Q: what is the most advanced handheld calculator in the world ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what is the most advanced handheld calculator in the world',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'the world',``
>  ``'thing': 'is the most advanced handheld calculator'}``
> ``___``
> ``Q: name a film in which jude law acted . ?``

> ``Intent: example``
> ``{'Question': 'name a film in which jude law acted .',``
>  ``'QuestionIntent': 'example',``
>  ``'property': 'jude law acted',``
>  ``'thing': 'a film'}``
> ``___``
> ``Q: who was secretary of state during the nixon administration ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was secretary of state during the nixon administration',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was secretary',``
>  ``'thing': 'state during the nixon administration'}``
> ``___``
> ``Q: what was the highest mountain on earth before mount everest was discovered ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what was the highest mountain on earth before mount everest was '``
>              ``'discovered',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the highest mountain on earth before mount everest was discovered'}``
> ``___``
> ``Q: how do i stop background noise in a car stereo ?``

> ``Intent: step_by_step``
> ``{'Question': 'how do i stop background noise in a car stereo',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'stop background noise car stereo'}``
> ``___``
> ``Q: what lawyer won the largest divorce settlement , 5 million , in u.s. history for sheika dena al-farri ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what lawyer won the largest divorce settlement  5 million  in '``
>              ``'u.s. history for sheika dena al-farri',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'the largest divorce settlement  5 million  in u.s. history for '``
>              ``'sheika dena al-farri',``
>  ``'thing': 'lawyer w'}``
> ``___``
> ``Q: who were the four famous founders of united artists ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who were the four famous founders of united artists',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'were the four famous founders',``
>  ``'thing': 'united artists'}``
> ``___``
> ``Q: who was the first actress to appear on a postage stamp ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the first actress to appear on a postage stamp',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the first actress',``
>  ``'thing': 'appear on a postage stamp'}``
> ``___``
> ``Q: what is a golf ball made of ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is a golf ball made of',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'a golf ball made of'}``
> ``___``
> ``Q: who invented the toothbrush ?``

> ``Intent: assign_entity``
> ``{'Question': 'who invented the toothbrush',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'invented the toothbrush'}``
> ``___``
> ``Q: when did the royal wedding of prince andrew and fergie take place ?``

> ``Intent: time``
> ``{'Question': 'when did the royal wedding of prince andrew and fergie take '``
>              ``'place',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the royal wedding of prince andrew and fergie take place'}``
> ``___``
> ``Q: who is the queen of holland ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is the queen of holland',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is the queen',``
>  ``'thing': 'holland'}``
> ``___``
> ``Q: what was introduced commercially by bayer a.g. of leverkusen , in 1899 ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what was introduced commercially by bayer a.g. of leverkusen  in '``
>              ``'1899',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'introduced commercially by bayer a.g',``
>  ``'thing': 'leverkusen  in 1899'}``
> ``___``
> ``Q: who created private detective philip marlowe ?``

> ``Intent: assign_entity``
> ``{'Question': 'who created private detective philip marlowe',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'created private detective philip marlowe'}``
> ``___``
> ``Q: is it raining outside ?``

> ``Intent: confirm``
> ``{'Question': 'is it raining outside',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'raining outside'}``
> ``___``
> ``Q: what 's the most commonly-spoken language in belgium ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': "what's the most commonly-spoken language in belgium",``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'belgium',``
>  ``'thing': 's the most commonly-spoken language'}``
> ``___``
> ``Q: what are the three winter months in the southern hemisphere ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what are the three winter months in the southern hemisphere',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'the southern hemisphere',``
>  ``'thing': 'are the three winter months'}``
> ``___``
> ``Q: how many pairs of legs does a lobster have ?``

> ``Intent: quantity``
> ``{'Question': 'how many pairs of legs does a lobster have',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'pairs of legs does a lobster have'}``
> ``___``
> ``Q: whose special bear 's creator was born on january 18 , 1779 ?``

> ``Intent: responsible_entity``
> ``{'Question': "whose special bear's creator was born on january 18  1779",``
>  ``'QuestionIntent': 'responsible_entity',``
>  ``'thing': "special bear's creator was born on january 18  1779"}``
> ``___``
> ``Q: what is considered the costliest disaster the insurance industry has ever faced ?``

> ``Intent: select_option``
> ``{'Question': 'what is considered the costliest disaster the insurance industry '``
>              ``'has ever faced',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'is considered the costliest disaster the insurance industry',``
>  ``'property': 'ever faced'}``
> ``___``
> ``Q: when was queen victoria born ?``

> ``Intent: time``
> ``{'Question': 'when was queen victoria born',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'queen victoria born'}``
> ``___``
> ``Q: what u.s. state lived under six flags ?``

> ``Intent: place``
> ``{'Question': 'what u.s. state lived under six flags',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'lived under six flags'}``
> ``___``
> ``Q: what girl 's name is `` teddy '' an affectionate form of ?``

> ``Intent: select_option``
> ``{'Question': "what girl's name is  teddy'' an affectionate form of",``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': "girl's name",``
>  ``'property': "teddy'' an affectionate form of"}``
> ``___``
> ``Q: what two european countries entered the war of american independence against the british ?``

> ``Intent: relate_attributes``
> ``{'Question': 'what two european countries entered the war of american '``
>              ``'independence against the british',``
>  ``'QuestionIntent': 'relate_attributes',``
>  ``'property': 'american independence against the british',``
>  ``'thing': 'two european countries entered the war'}``
> ``___``
> ``Q: what is an annotated bibliography ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is an annotated bibliography',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'an annotated bibliography'}``
> ``___``
> ``Q: who won the superbowl in ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who won the superbowl in',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'w',``
>  ``'thing': 'the superbowl in'}``
> ``___``
> ``Q: where can i find information on the narragansett indians and other tribes in rhode island ?``

> ``Intent: place``
> ``{'Question': 'where can i find information on the narragansett indians and '``
>              ``'other tribes in rhode island',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'can i find information on the narragansett indians and other tribes '``
>           ``'in rhode island'}``
> ``___``
> ``Q: could someone give me the dimensions ?``

> ``Intent: hability_check``
> ``{'Question': 'could someone give me the dimensions',``
>  ``'QuestionIntent': 'hability_check',``
>  ``'hability': 'dimensions',``
>  ``'thing': 'someone give me'}``
> ``___``
> ``Q: when was the battle of the somme fought ?``

> ``Intent: time``
> ``{'Question': 'when was the battle of the somme fought',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the battle of the somme fought'}``
> ``___``
> ``Q: which two states enclose chesapeake bay ?``

> ``Intent: select_option``
> ``{'Question': 'which two states enclose chesapeake bay',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'two states enclose chesapeake bay'}``
> ``___``
> ``Q: what is the origin of head lice ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the origin of head lice',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the origin',``
>  ``'thing': 'head lice'}``
> ``___``
> ``Q: what does god create in the first sentence of the bible ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what does god create in the first sentence of the bible',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'god create in the first sentence',``
>  ``'thing': 'the bible'}``
> ``___``
> ``Q: whose video is titled shape up with arnold ?``

> ``Intent: responsible_entity``
> ``{'Question': 'whose video is titled shape up with arnold',``
>  ``'QuestionIntent': 'responsible_entity',``
>  ``'thing': 'video is titled shape up with arnold'}``
> ``___``
> ``Q: who invented the stock ticker in 1870 ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who invented the stock ticker in 1870',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'invented the stock ticker',``
>  ``'thing': '1870'}``
> ``___``
> ``Q: which condiment was once sold as a patent medicine ?``

> ``Intent: select_option``
> ``{'Question': 'which condiment was once sold as a patent medicine',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'condiment was once sold as a patent medicine'}``
> ``___``
> ``Q: why were the american soldiers in wwi called `` doughboys ''``

> ``Intent: explanation``
> ``{'Question': "why were the american soldiers in wwi called  doughboys''",``
>  ``'QuestionIntent': 'explanation',``
>  ``'statement': 'the american soldiers in wwi called  doughboys'}``
> ``___``
> ``Q: who was lauren bacall 's first husband ?``

> ``Intent: assign_entity``
> ``{'Question': "who was lauren bacall's first husband",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': "was lauren bacall's first husband"}``
> ``___``
> ``Q: who developed the first polio vaccine ?``

> ``Intent: assign_entity``
> ``{'Question': 'who developed the first polio vaccine',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'developed the first polio vaccine'}``
> ``___``
> ``Q: what is a fear of food ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is a fear of food',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'a fear',``
>  ``'thing': 'food'}``
> ``___``
> ``Q: when was london 's docklands light railway constructed ?``

> ``Intent: time``
> ``{'Question': "when was london's docklands light railway constructed",``
>  ``'QuestionIntent': 'time',``
>  ``'thing': "london's docklands light railway constructed"}``
> ``___``
> ``Q: can it be used for a gas drier ?``

> ``Intent: hability_check``
> ``{'Question': 'can it be used for a gas drier',``
>  ``'QuestionIntent': 'hability_check',``
>  ``'hability': 'used for a gas drier',``
>  ``'thing': 'it'}``
> ``___``
> ``Q: what country did the nile river originate in ?``

> ``Intent: place``
> ``{'Question': 'what country did the nile river originate in',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'the nile river originate in'}``
> ``___``
> ``Q: what mountains lie between the arkansas and missouri rivers ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what mountains lie between the arkansas and missouri rivers',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'mountains lie between the arkans',``
>  ``'thing': 'and missouri rivers'}``
> ``___``
> ``Q: what classical spanish writer warned : `` all that glitters is not gold '' ?``

> ``Intent: select_option``
> ``{'Question': 'what classical spanish writer warned :  all that glitters is not '``
>              ``"gold''",``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'classical spanish writer warned :  all that glitters',``
>  ``'property': 'not gold'}``
> ``___``
> ``Q: who is the only prime minister of canada to serve 22 years but not necessarily consecutively ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is the only prime minister of canada to serve 22 years but '``
>              ``'not necessarily consecutively',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is the only prime minister',``
>  ``'thing': 'canada to serve 22 years but not necessarily consecutively'}``
> ``___``
> ``Q: who invented the game scrabble ?``

> ``Intent: assign_entity``
> ``{'Question': 'who invented the game scrabble',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'invented the game scrabble'}``
> ``___``
> ``Q: how many wives did brigham young have ?``

> ``Intent: quantity``
> ``{'Question': 'how many wives did brigham young have',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'wives did brigham young have'}``
> ``___``
> ``Q: who is desmond tutu ?``

> ``Intent: assign_entity``
> ``{'Question': 'who is desmond tutu',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'is desmond tutu'}``
> ``___``
> ``Q: what is a canada two-penny black ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is a canada two-penny black',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'a canada two-penny black'}``
> ``___``
> ``Q: how many sperm cells are in an average ejaculation ?``

> ``Intent: quantity``
> ``{'Question': 'how many sperm cells are in an average ejaculation',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'sperm cells are in an average ejaculation'}``
> ``___``
> ``Q: who made the first airplane that could fly ?``

> ``Intent: assign_entity``
> ``{'Question': 'who made the first airplane that could fly',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'made the first airplane that could fly'}``
> ``___``
> ``Q: what is the oldest profession ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is the oldest profession',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the oldest profession'}``
> ``___``
> ``Q: who makes chicken `` finger lickin '' good ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who makes chicken  finger lickin'' good",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'makes chicken  finger lick',``
>  ``'thing': 'good'}``
> ``___``
> ``Q: which doonesbury character was likely to turn into a werewolf ?``

> ``Intent: select_option``
> ``{'Question': 'which doonesbury character was likely to turn into a werewolf',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'doonesbury character was likely to turn into a werewolf'}``
> ``___``
> ``Q: who was damocles ?``

> ``Intent: assign_entity``
> ``{'Question': 'who was damocles',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'was damocles'}``
> ``___``
> ``Q: who was tiny tim 's father ?``

> ``Intent: assign_entity``
> ``{'Question': "who was tiny tim's father",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': "was tiny tim's father"}``
> ``___``
> ``Q: when did they canonize the bible ?``

> ``Intent: time``
> ``{'Question': 'when did they canonize the bible',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'they canonize the bible'}``
> ``___``
> ``Q: what 's the official animal of canada ?``

> ``Intent: relate_attributes``
> ``{'Question': "what's the official animal of canada",``
>  ``'QuestionIntent': 'relate_attributes',``
>  ``'property': 'canada',``
>  ``'thing': 's the official animal'}``
> ``___``
> ``Q: who is the actress bette davis once said she wished she looked like ?``

> ``Intent: assign_entity``
> ``{'Question': 'who is the actress bette davis once said she wished she looked '``
>              ``'like',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'is the actress bette davis once said she wished she looked like'}``
> ``___``
> ``Q: who danced into stardom with fred astaire in 1941 's you 'll never get rich ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who danced into stardom with fred astaire in 1941's you'll never "``
>              ``'get rich',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'danced in',``
>  ``'thing': "stardom with fred astaire in 1941's you'll never get rich"}``
> ``___``
> ``Q: mccarren airport is located in what city ?``

> ``Intent: unknown``
> ``{'Question': 'mccarren airport is located in what city',``
>  ``'QuestionIntent': 'unknown'}``
> ``___``
> ``Q: where are the tropical rain forest distributions ?``

> ``Intent: place``
> ``{'Question': 'where are the tropical rain forest distributions',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'the tropical rain forest distributions'}``
> ``___``
> ``Q: who betrayed norway to the nazis ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who betrayed norway to the nazis',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'betrayed norway',``
>  ``'thing': 'the nazis'}``
> ``___``
> ``Q: which city has more people?``

> ``Intent: select_option``
> ``{'Question': 'which city has more people',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'city has more people'}``
> ``___``
> ``Q: what are the two languages of malta ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what are the two languages of malta',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the two languages',``
>  ``'thing': 'malta'}``
> ``___``
> ``Q: where on the internet can i find a song lyrics database similar to the international lyrics server ?``

> ``Intent: place``
> ``{'Question': 'where on the internet can i find a song lyrics database similar '``
>              ``'to the international lyrics server',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'on the internet can i find a song lyrics database similar to the '``
>           ``'international lyrics server'}``
> ``___``
> ``Q: who was the only president to serve two nonconsecutive terms ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the only president to serve two nonconsecutive terms',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the only president',``
>  ``'thing': 'serve two nonconsecutive terms'}``
> ``___``
> ``Q: where 's the 19th hole on a golf course ?``

> ``Intent: place``
> ``{'Question': "where's the 19th hole on a golf course",``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'the 19th hole on a golf course'}``
> ``___``
> ``Q: what actor starred in 1980 's blue lagoon , 1982 's the pirate movie and 1983 's a night in heaven ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': "what actor starred in 1980's blue lagoon  1982's the pirate "``
>              ``"movie and 1983's a night in heaven",``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': "1980's blue lagoon  1982's the pirate movie and 1983's a night "``
>              ``'in heaven',``
>  ``'thing': 'actor starred'}``
> ``___``
> ``Q: who played the ringo kid in the 1939 film stagecoach ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who played the ringo kid in the 1939 film stagecoach',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'played the ringo kid',``
>  ``'thing': 'the 1939 film stagecoach'}``
> ``___``
> ``Q: how can i get some free technical information on electric vehicle ?``

> ``Intent: step_by_step``
> ``{'Question': 'how can i get some free technical information on electric '``
>              ``'vehicle',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'get some free technical information on electric vehicle'}``
> ``___``
> ``Q: hazmat stands for what ?``

> ``Intent: unknown``
> ``{'Question': 'hazmat stands for what', 'QuestionIntent': 'unknown'}``
> ``___``
> ``Q: what is mississippi 's state animal ?``

> ``Intent: retrieve_information``
> ``{'Question': "what is mississippi's state animal",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': "mississippi's state animal"}``
> ``___``
> ``Q: what percentage of americans own their homes ?``

> ``Intent: relate_attributes``
> ``{'Question': 'what percentage of americans own their homes',``
>  ``'QuestionIntent': 'relate_attributes',``
>  ``'property': 'americans own their homes',``
>  ``'thing': 'percentage'}``
> ``___``
> ``Q: what broadway musical was inspired by cervantes 's don quixote ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': "what broadway musical was inspired by cervantes's don quixote",``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'quixote',``
>  ``'thing': "broadway musical was inspired by cervantes's d"}``
> ``___``
> ``Q: what athlete makes the most money from sports merchandise sales ?``

> ``Intent: relate_attributes``
> ``{'Question': 'what athlete makes the most money from sports merchandise sales',``
>  ``'QuestionIntent': 'relate_attributes',``
>  ``'property': 'the most money from sports merchandise sales',``
>  ``'thing': 'athlete'}``
> ``___``
> ``Q: what color are school buses ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what color are school buses',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'color are school buses'}``
> ``___``
> ``Q: how long until sunset?``

> ``Intent: duration``
> ``{'Question': 'how long until sunset',``
>  ``'QuestionIntent': 'duration',``
>  ``'statement': 'until sunset'}``
> ``___``
> ``Q: what country are godiva chocolates from ?``

> ``Intent: place``
> ``{'Question': 'what country are godiva chocolates from',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'godiva chocolates from'}``
> ``___``
> ``Q: who was nicknamed the little corporal ?``

> ``Intent: assign_entity``
> ``{'Question': 'who was nicknamed the little corporal',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'was nicknamed the little corporal'}``
> ``___``
> ``Q: what is a film starring jude law ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is a film starring jude law',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'a film starring jude law'}``
> ``___``
> ``Q: what was the name of the lawyer who represented randy craft ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what was the name of the lawyer who represented randy craft',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the name',``
>  ``'thing': 'the lawyer who represented randy craft'}``
> ``___``
> ``Q: how do i log on to home page at headquarters u.s. european command ?``

> ``Intent: step_by_step``
> ``{'Question': 'how do i log on to home page at headquarters u.s. european '``
>              ``'command',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'log on home page at headquarters u.s. european command'}``
> ``___``
> ``Q: how many community chest cards are there in monopoly ?``

> ``Intent: quantity``
> ``{'Question': 'how many community chest cards are there in monopoly',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'community chest cards are there in monopoly'}``
> ``___``
> ``Q: what did the only repealed amendment to the u.s. constitution deal with ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what did the only repealed amendment to the u.s. constitution '``
>              ``'deal with',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the only repealed amendment to the u.s. constitution deal with'}``
> ``___``
> ``Q: when did spain and korea start ambassadorial relations ?``

> ``Intent: time``
> ``{'Question': 'when did spain and korea start ambassadorial relations',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'spain and korea start ambassadorial relations'}``
> ``___``
> ``Q: how can i find online spelling , and punctuation drills for my 6th grader ?``

> ``Intent: step_by_step``
> ``{'Question': 'how can i find online spelling  and punctuation drills for my '``
>              ``'6th grader',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'find online spelling and punctuation drills my 6th grader'}``
> ``___``
> ``Q: where can i find the names of all the 15 pokemon ?``

> ``Intent: place``
> ``{'Question': 'where can i find the names of all the 15 pokemon',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'can i find the names of all the 15 pokemon'}``
> ``___``
> ``Q: who did sonny liston succeed as world heavyweight boxing champion ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who did sonny liston succeed as world heavyweight boxing '``
>              ``'champion',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'did sonny list',``
>  ``'thing': 'succeed as world heavyweight boxing champion'}``
> ``___``
> ``Q: what country did king gustav v reign over from 197 to 195 ?``

> ``Intent: place``
> ``{'Question': 'what country did king gustav v reign over from 197 to 195',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'king gustav v reign over from 197 to 195'}``
> ``___``
> ``Q: what fastener did whitcomb judson patent in 1893 ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what fastener did whitcomb judson patent in 1893',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'fastener',``
>  ``'thing': 'whitcomb judson patent in 1893'}``
> ``___``
> ``Q: where did indian pudding come from ?``

> ``Intent: place``
> ``{'Question': 'where did indian pudding come from',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'indian pudding come from'}``
> ``___``
> ``Q: who is the monarch of the united kingdom ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is the monarch of the united kingdom',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is the monarch',``
>  ``'thing': 'the united kingdom'}``
> ``___``
> ``Q: who is actress goldie hawn 's current actor boyfriend ?``

> ``Intent: assign_entity``
> ``{'Question': "who is actress goldie hawn's current actor boyfriend",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': "is actress goldie hawn's current actor boyfriend"}``
> ``___``
> ``Q: how is answers.com different from knowpost.com ?``

> ``Intent: unique_attributes``
> ``{'Question': 'how is answers.com different from knowpost.com',``
>  ``'QuestionIntent': 'unique_attributes',``
>  ``'object': 'knowpost.com',``
>  ``'subject': 'answers.com'}``
> ``___``
> ``Q: who was the first black to be head coach of a major league pro sports team ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the first black to be head coach of a major league pro '``
>              ``'sports team',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the first black',``
>  ``'thing': 'be head coach of a major league pro sports team'}``
> ``___``
> ``Q: what information can you get me on fairground park in st. louis``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what information can you get me on fairground park in st. louis',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'can you get me on fairground park in st. louis',``
>  ``'thing': 'informati'}``
> ``___``
> ``Q: who were the `` filthiest people alive ?``

> ``Intent: assign_entity``
> ``{'Question': 'who were the  filthiest people alive',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'were the  filthiest people alive'}``
> ``___``
> ``Q: are fishes born on land ?``

> ``Intent: confirm_location``
> ``{'Question': 'are fishes born on land',``
>  ``'QuestionIntent': 'confirm_location',``
>  ``'location': 'land',``
>  ``'thing': 'fishes born'}``
> ``___``
> ``Q: what president lived at 219 north delaware street , independence , missouri ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what president lived at 219 north delaware street  independence  '``
>              ``'missouri',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': '219 north delaware street  independence  missouri',``
>  ``'thing': 'president lived'}``
> ``___``
> ``Q: where can i find a `` fifth element '' screensaver ?``

> ``Intent: place``
> ``{'Question': "where can i find a  fifth element'' screensaver",``
>  ``'QuestionIntent': 'place',``
>  ``'thing': "can i find a  fifth element'' screensaver"}``
> ``___``
> ``Q: the italian artist , maurizio pellegrin , is how old ?``

> ``Intent: age``
> ``{'Question': 'the italian artist  maurizio pellegrin  is how old',``
>  ``'QuestionIntent': 'age',``
>  ``'query': 'italian artist maurizio pellegrin'}``
> ``___``
> ``Q: what plant is rum made from ?``

> ``Intent: select_option``
> ``{'Question': 'what plant is rum made from',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'plant',``
>  ``'property': 'rum made from'}``
> ``___``
> ``Q: what kind of books does fodor 's publish ?``

> ``Intent: describe_attribute``
> ``{'Question': "what kind of books does fodor's publish",``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'kind of books',``
>  ``'thing': "fodor's publish"}``
> ``___``
> ``Q: define the pheonix club ?``

> ``Intent: retrieve_information``
> ``{'Question': 'define the pheonix club',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the pheonix club'}``
> ``___``
> ``Q: where can i find out the top 1 singles ?``

> ``Intent: place``
> ``{'Question': 'where can i find out the top 1 singles',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'can i find out the top 1 singles'}``
> ``___``
> ``Q: is this easier to pull out than the plastic stopper ?``

> ``Intent: confirm``
> ``{'Question': 'is this easier to pull out than the plastic stopper',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'easier to pull out than the plastic stopper'}``
> ``___``
> ``Q: whose first presidential order was : `` let 's get this goddamn thing airborne '' ?``

> ``Intent: responsible_entity``
> ``{'Question': "whose first presidential order was :  let's get this goddamn "``
>              ``"thing airborne''",``
>  ``'QuestionIntent': 'responsible_entity',``
>  ``'thing': "first presidential order was :  let's get this goddamn thing "``
>           ``'airborne'}``
> ``___``
> ``Q: is it possible to calibrate ?``

> ``Intent: confirm``
> ``{'Question': 'is it possible to calibrate',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'possible to calibrate'}``
> ``___``
> ``Q: what is the web address of the list of e-mail addresses of members of the house of representatives ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the web address of the list of e-mail addresses of '``
>              ``'members of the house of representatives',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the web address',``
>  ``'thing': 'the list of e-mail addresses of members of the house of '``
>           ``'representatives'}``
> ``___``
> ``Q: how many casinos are in atlantic city , nj ?``

> ``Intent: quantity``
> ``{'Question': 'how many casinos are in atlantic city  nj',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'casinos are in atlantic city  nj'}``
> ``___``
> ``Q: who is luke skywalker 's father ?``

> ``Intent: assign_entity``
> ``{'Question': "who is luke skywalker's father",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': "is luke skywalker's father"}``
> ``___``
> ``Q: what was the name of the 187s irish terrorist group in pennsylvania mining areas ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what was the name of the 187s irish terrorist group in '``
>              ``'pennsylvania mining areas',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the name',``
>  ``'thing': 'the 187s irish terrorist group in pennsylvania mining areas'}``
> ``___``
> ``Q: which country is australia 's largest export market ?``

> ``Intent: select_option``
> ``{'Question': "which country is australia's largest export market",``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': "country is australia's largest export market"}``
> ``___``
> ``Q: what are the powers and weaknesses of green lantern 's ring ?``

> ``Intent: describe_attribute``
> ``{'Question': "what are the powers and weaknesses of green lantern's ring",``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the powers and weaknesses',``
>  ``'thing': "green lantern's ring"}``
> ``___``
> ``Q: what cbs soap opera was interrupted by the bulletin of john f. kennedy 's assassination ?``

> ``Intent: relate_attributes``
> ``{'Question': 'what cbs soap opera was interrupted by the bulletin of john f. '``
>              ``"kennedy's assassination",``
>  ``'QuestionIntent': 'relate_attributes',``
>  ``'property': "john f. kennedy's assassination",``
>  ``'thing': 'cbs soap opera was interrupted by the bulletin'}``
> ``___``
> ``Q: how many people on the ground were killed from the bombing of pan am flight 103 over lockerbie , scotland , december 21 , cd . ?``

> ``Intent: quantity``
> ``{'Question': 'how many people on the ground were killed from the bombing of '``
>              ``'pan am flight 103 over lockerbie  scotland  december 21  cd .',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'people on the ground were killed from the bombing of pan am flight '``
>           ``'103 over lockerbie  scotland  december 21  cd'}``
> ``___``
> ``Q: in what year did thatcher become prime minister ?``

> ``Intent: time``
> ``{'Question': 'in what year did thatcher become prime minister',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'thatcher become prime minister'}``
> ``___``
> ``Q: how many americans fought for the british in the american revolution ?``

> ``Intent: quantity``
> ``{'Question': 'how many americans fought for the british in the american '``
>              ``'revolution',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'americans fought for the british in the american revolution'}``
> ``___``
> ``Q: when is the thai new year ?``

> ``Intent: time``
> ``{'Question': 'when is the thai new year',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the thai new year'}``
> ``___``
> ``Q: to what does microsoft 's windows 3 owe its success ?``

> ``Intent: unknown``
> ``{'Question': "to what does microsoft's windows 3 owe its success",``
>  ``'QuestionIntent': 'unknown'}``
> ``___``
> ``Q: what was the u.s. highway death toll in 1969 ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what was the u.s. highway death toll in 1969',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': '1969',``
>  ``'thing': 'was the u.s. highway death toll'}``
> ``___``
> ``Q: who did doris day mean when she said : `` i call him ernie because he 's certainly no rock '' ?``

> ``Intent: assign_entity``
> ``{'Question': 'who did doris day mean when she said :  i call him ernie because '``
>              ``"he's certainly no rock''",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'did doris day mean when she said :  i call him ernie because '``
>               ``"he's certainly no rock"}``
> ``___``
> ``Q: what poem contains the line , `` grow old with me the best is yet to be '' . ?``

> ``Intent: select_option``
> ``{'Question': 'what poem contains the line   grow old with me the best is yet '``
>              ``"to be'' .",``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'poem contains the line   grow old with me the best',``
>  ``'property': 'yet to be'}``
> ``___``
> ``Q: what soviet leader owned a rolls-royce ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what soviet leader owned a rolls-royce',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'soviet leader owned a rolls-royce'}``
> ``___``
> ``Q: who was the first coach of the cleveland browns ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the first coach of the cleveland browns',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the first coach',``
>  ``'thing': 'the cleveland browns'}``
> ``___``
> ``Q: what schools in the washington , dc nn nn vbp nn nn nn nn . ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what schools in the washington  dc nn nn vbp nn nn nn nn .',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'the washington  dc nn nn vbp nn nn nn nn',``
>  ``'thing': 'schools'}``
> ``___``
> ``Q: who made the most appearances in the center square on hollywood squares ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who made the most appearances in the center square on hollywood '``
>              ``'squares',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'made the most appearances',``
>  ``'thing': 'the center square on hollywood squares'}``
> ``___``
> ``Q: who holds the career record for the most major league home runs ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who holds the career record for the most major league home runs',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'holds the career record',``
>  ``'thing': 'the most major league home runs'}``
> ``___``
> ``Q: what does s.o.s. stand for ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what does s.o.s. stand for',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 's.o.s. stand for'}``
> ``___``
> ``Q: what predators exist on antarctica ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what predators exist on antarctica',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'antarctica',``
>  ``'thing': 'predators exist'}``
> ``___``
> ``Q: what did shostakovich write for rostropovich ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what did shostakovich write for rostropovich',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'did shostakovich write',``
>  ``'thing': 'rostropovich'}``
> ``___``
> ``Q: when did nostradamus believe world war iii would begin ?``

> ``Intent: time``
> ``{'Question': 'when did nostradamus believe world war iii would begin',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'nostradamus believe world war iii would begin'}``
> ``___``
> ``Q: who was gerald ford 's vice president ?``

> ``Intent: assign_entity``
> ``{'Question': "who was gerald ford's vice president",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': "was gerald ford's vice president"}``
> ``___``
> ``Q: who was the last woman executed in england ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the last woman executed in england',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the last woman executed',``
>  ``'thing': 'england'}``
> ``___``
> ``Q: what is the origin of the name katie ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the origin of the name katie',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the origin',``
>  ``'thing': 'the name katie'}``
> ``___``
> ``Q: what is the brightest star visible from earth ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what is the brightest star visible from earth',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'earth',``
>  ``'thing': 'is the brightest star visible'}``
> ``___``
> ``Q: what were popular songs and types of songs in the 1920s ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what were popular songs and types of songs in the 1920s',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'popular songs and types',``
>  ``'thing': 'songs in the 1920s'}``
> ``___``
> ``Q: who played sally rogers on the dick van dyke show ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who played sally rogers on the dick van dyke show',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'played sally rogers',``
>  ``'thing': 'the dick van dyke show'}``
> ``___``
> ``Q: how do you find oxidation numbers ?``

> ``Intent: step_by_step``
> ``{'Question': 'how do you find oxidation numbers',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'you find oxidation numbers'}``
> ``___``
> ``Q: who was the king who signed the magna carta ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the king who signed the magna carta',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the king',``
>  ``'thing': 'signed the magna carta'}``
> ``___``
> ``Q: what 's the second-most-used vowel in english ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': "what's the second-most-used vowel in english",``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'english',``
>  ``'thing': 's the second-most-used vowel'}``
> ``___``
> ``Q: who created maudie frickett ?``

> ``Intent: assign_entity``
> ``{'Question': 'who created maudie frickett',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'created maudie frickett'}``
> ``___``
> ``Q: what sport do you shag flies in ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what sport do you shag flies in',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'sport do you shag flies in'}``
> ``___``
> ``Q: when did the bounty mutiny take place ?``

> ``Intent: time``
> ``{'Question': 'when did the bounty mutiny take place',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the bounty mutiny take place'}``
> ``___``
> ``Q: what children 's tale contains the line : `` come , cinderslut , and hold this skein of wool for me '' ?``

> ``Intent: select_option``
> ``{'Question': "what children's tale contains the line :  come  cinderslut  and "``
>              ``"hold this skein of wool for me''",``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': "children's tale contains the line :  come  cinderslut  and hold th",``
>  ``'property': 'skein of wool for me'}``
> ``___``
> ``Q: what did richard feynman say upon hearing he would receive the nobel prize in physics ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what did richard feynman say upon hearing he would receive the '``
>              ``'nobel prize in physics',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'richard feynman say upon hearing he would receive the nobel prize '``
>           ``'in physics'}``
> ``___``
> ``Q: what time does the flight leave ?``

> ``Intent: time``
> ``{'Question': 'what time does the flight leave',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the flight leave'}``
> ``___``
> ``Q: what holidays are celebrated in ireland ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what holidays are celebrated in ireland',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'ireland',``
>  ``'thing': 'holidays are celebrated'}``
> ``___``
> ``Q: how can i find out which cities have cable-modem access ?``

> ``Intent: step_by_step``
> ``{'Question': 'how can i find out which cities have cable-modem access',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'find out cities cable-modem access'}``
> ``___``
> ``Q: who portrayed the cowardly lion in the wizard of oz ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who portrayed the cowardly lion in the wizard of oz',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'portrayed the cowardly li',``
>  ``'thing': 'in the wizard of oz'}``
> ``___``
> ``Q: cnn is the abbreviation for what ?``

> ``Intent: unknown``
> ``{'Question': 'cnn is the abbreviation for what', 'QuestionIntent': 'unknown'}``
> ``___``
> ``Q: what is the temperature for baking peachy oat muffins ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the temperature for baking peachy oat muffins',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'is the temperature',``
>  ``'thing': 'baking peachy oat muffins'}``
> ``___``
> ``Q: who said : `` what contemptible scoundrel stole the cork from my lunch ? ''``

> ``Intent: assign_entity``
> ``{'Question': 'who said :  what contemptible scoundrel stole the cork from my '``
>              ``"lunch ''",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'said :  what contemptible scoundrel stole the cork from my '``
>               ``'lunch'}``
> ``___``
> ``Q: where are the 49 steps ?``

> ``Intent: place``
> ``{'Question': 'where are the 49 steps',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'the 49 steps'}``
> ``___``
> ``Q: how many gutenberg bibles are there ?``

> ``Intent: quantity``
> ``{'Question': 'how many gutenberg bibles are there',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'gutenberg bibles are there'}``
> ``___``
> ``Q: in what sport are these following numbers relevant : 118 , 126 , 134 , 142 , 15 , 158 , 167 , 177 , and 19 ?``

> ``Intent: select_option``
> ``{'Question': 'in what sport are these following numbers relevant : 118  126  '``
>              ``'134  142  15  158  167  177  and 19',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'sport are these following numbers relevant : 118  126  134  142  '``
>            ``'15  158  167  177  and 19'}``
> ``___``
> ``Q: what is the nickname for the state of mississippi ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the nickname for the state of mississippi',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the nickname for the state',``
>  ``'thing': 'mississippi'}``
> ``___``
> ``Q: when was the hoover dam constructed ?``

> ``Intent: time``
> ``{'Question': 'when was the hoover dam constructed',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the hoover dam constructed'}``
> ``___``
> ``Q: what 's the common name for acetylsalicylic acid ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': "what's the common name for acetylsalicylic acid",``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'name for acetylsalicylic acid',``
>  ``'thing': 's the comm'}``
> ``___``
> ``Q: what kind of education do i need to become a flight attendant ?``

> ``Intent: relate_attributes``
> ``{'Question': 'what kind of education do i need to become a flight attendant',``
>  ``'QuestionIntent': 'relate_attributes',``
>  ``'property': 'education do i need to become a flight attendant',``
>  ``'thing': 'kind'}``
> ``___``
> ``Q: who penned : `` neither a borrower nor a lender be '' ?``

> ``Intent: assign_entity``
> ``{'Question': "who penned :  neither a borrower nor a lender be''",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'penned :  neither a borrower nor a lender be'}``
> ``___``
> ``Q: who fired maria ybarra from her position in san diego council ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who fired maria ybarra from her position in san diego council',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'fired maria ybarra from her positi',``
>  ``'thing': 'in san diego council'}``
> ``___``
> ``Q: when did princess diana and prince charles get married ?``

> ``Intent: time``
> ``{'Question': 'when did princess diana and prince charles get married',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'princess diana and prince charles get married'}``
> ``___``
> ``Q: who is karenna gore , al gore 's oldest daughter , married to ?``

> ``Intent: assign_entity``
> ``{'Question': "who is karenna gore  al gore's oldest daughter  married to",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': "is karenna gore  al gore's oldest daughter  married to"}``
> ``___``
> ``Q: who portrayed etta place , companion to butch cassidey and the sundance kid ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who portrayed etta place  companion to butch cassidey and the '``
>              ``'sundance kid',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'portrayed etta place  compani',``
>  ``'thing': 'to butch cassidey and the sundance kid'}``
> ``___``
> ``Q: what makes thunder ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what makes thunder',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'makes thunder'}``
> ``___``
> ``Q: who does shakespeare 's antonio borrow 3 , 0 ducats from ?``

> ``Intent: assign_entity``
> ``{'Question': "who does shakespeare's antonio borrow 3  0 ducats from",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': "does shakespeare's antonio borrow 3  0 ducats from"}``
> ``___``
> ``Q: who made a boat out of gopher wood ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who made a boat out of gopher wood',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'made a boat out',``
>  ``'thing': 'gopher wood'}``
> ``___``
> ``Q: what time are you planning to leave ?``

> ``Intent: time``
> ``{'Question': 'what time are you planning to leave',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'you planning to leave'}``
> ``___``
> ``Q: what fraction of a beaver 's life is spent swimming ?``

> ``Intent: select_option``
> ``{'Question': "what fraction of a beaver's life is spent swimming",``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': "fraction of a beaver's life",``
>  ``'property': 'spent swimming'}``
> ``___``
> ``Q: what tv sitcom character had the maiden name ethel potter ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what tv sitcom character had the maiden name ethel potter',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'tv sitcom character had the maiden name ethel potter'}``
> ``___``
> ``Q: what golfing accessory was patented by george grant on december 12 ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what golfing accessory was patented by george grant on december '``
>              ``'12',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'december 12',``
>  ``'thing': 'golfing accessory was patented by george grant'}``
> ``___``
> ``Q: when did the chernobyl nuclear accident occur ?``

> ``Intent: time``
> ``{'Question': 'when did the chernobyl nuclear accident occur',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the chernobyl nuclear accident occur'}``
> ``___``
> ``Q: how do you correctly say the word ` qigong ' ?``

> ``Intent: step_by_step``
> ``{'Question': "how do you correctly say the word  qigong'",``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'you correctly say word qigong'}``
> ``___``
> ``Q: what do flatfish eat ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what do flatfish eat',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'flatfish eat'}``
> ``___``
> ``Q: what song served as the closing theme of the johnny cash show ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what song served as the closing theme of the johnny cash show',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'song served',``
>  ``'thing': 'the closing theme of the johnny cash show'}``
> ``___``
> ``Q: how many hearts does an octopus have ?``

> ``Intent: quantity``
> ``{'Question': 'how many hearts does an octopus have',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'hearts does an octopus have'}``
> ``___``
> ``Q: who invented the game bowling ?``

> ``Intent: assign_entity``
> ``{'Question': 'who invented the game bowling',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'invented the game bowling'}``
> ``___``
> ``Q: who is stationed at camp swampy in the comic strips ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is stationed at camp swampy in the comic strips',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is stationed at camp swampy',``
>  ``'thing': 'the comic strips'}``
> ``___``
> ``Q: when are sheep shorn ?``

> ``Intent: time``
> ``{'Question': 'when are sheep shorn',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'sheep shorn'}``
> ``___``
> ``Q: how is the election of a new pope announced to the world ?``

> ``Intent: step_by_step``
> ``{'Question': 'how is the election of a new pope announced to the world',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'election new pope announced world'}``
> ``___``
> ``Q: what city has the world 's longest subway system ?``

> ``Intent: select_option``
> ``{'Question': "what city has the world's longest subway system",``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'city',``
>  ``'property': "the world's longest subway system"}``
> ``___``
> ``Q: can it be cut to fit ?``

> ``Intent: hability_check``
> ``{'Question': 'can it be cut to fit',``
>  ``'QuestionIntent': 'hability_check',``
>  ``'hability': 'cut to fit',``
>  ``'thing': 'it'}``
> ``___``
> ``Q: what was the name of betty boop 's dog ?``

> ``Intent: describe_attribute``
> ``{'Question': "what was the name of betty boop's dog",``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the name',``
>  ``'thing': "betty boop's dog"}``
> ``___``
> ``Q: what actress has received the most oscar nominations ?``

> ``Intent: select_option``
> ``{'Question': 'what actress has received the most oscar nominations',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'actress',``
>  ``'property': 'received the most oscar nominations'}``
> ``___``
> ``Q: who replaced bert parks as the host of the miss america pageant ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who replaced bert parks as the host of the miss america pageant',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'replaced bert parks as the host',``
>  ``'thing': 'the miss america pageant'}``
> ``___``
> ``Q: what are the world 's four oceans ?``

> ``Intent: retrieve_information``
> ``{'Question': "what are the world's four oceans",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': "the world's four oceans"}``
> ``___``
> ``Q: what is colin powell best known for ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what is colin powell best known for',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'powell best known for',``
>  ``'thing': 'is col'}``
> ``___``
> ``Q: what do bicornate animals have two of ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what do bicornate animals have two of',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'bicornate animals have two of'}``
> ``___``
> ``Q: what is a caldera ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is a caldera',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'a caldera'}``
> ``___``
> ``Q: what is the name of the city that maurizio pellegrin lives in ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the name of the city that maurizio pellegrin lives in',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the name',``
>  ``'thing': 'the city that maurizio pellegrin lives in'}``
> ``___``
> ``Q: what organization 's offices were broken into at watergate in 1972 ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': "what organization's offices were broken into at watergate in "``
>              ``'1972',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 's offices were broken into at watergate in 1972',``
>  ``'thing': 'organizati'}``
> ``___``
> ``Q: name alvin 's brothers ?``

> ``Intent: example``
> ``{'Question': "name alvin's brothers",``
>  ``'QuestionIntent': 'example',``
>  ``'thing': "alvin's brothers"}``
> ``___``
> ``Q: what did dan aykroyd and john belushi quit saturday night live to become ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what did dan aykroyd and john belushi quit saturday night live '``
>              ``'to become',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'dan aykroyd and john belushi quit saturday night live to become'}``
> ``___``
> ``Q: who built the first successful stern wheel steamboat ?``

> ``Intent: assign_entity``
> ``{'Question': 'who built the first successful stern wheel steamboat',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'built the first successful stern wheel steamboat'}``
> ``___``
> ``Q: how many degrees cooler is the inside of a cucumber than the air outside ?``

> ``Intent: quantity``
> ``{'Question': 'how many degrees cooler is the inside of a cucumber than the air '``
>              ``'outside',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'degrees cooler is the inside of a cucumber than the air outside'}``
> ``___``
> ``Q: what does inri stand for when used on jesus ' cross ?``

> ``Intent: describe_attribute``
> ``{'Question': "what does inri stand for when used on jesus' cross",``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'does inri stand',``
>  ``'thing': "when used on jesus' cross"}``
> ``___``
> ``Q: what are the five most expensive cities in the world ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what are the five most expensive cities in the world',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'the world',``
>  ``'thing': 'are the five most expensive cities'}``
> ``___``
> ``Q: what are the most common elements in the earth 's crust ?``

> ``Intent: retrieve_information``
> ``{'Question': "what are the most common elements in the earth's crust",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': "the most common elements in the earth's crust"}``
> ``___``
> ``Q: what is the historical relationship of catholic church and bingo ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the historical relationship of catholic church and bingo',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the historical relationship',``
>  ``'thing': 'catholic church and bingo'}``
> ``___``
> ``Q: are you deaf ?``

> ``Intent: query_action``
> ``{'Question': 'are you deaf', 'QuestionIntent': 'query_action', 'action': 'deaf'}``
> ``___``
> ``Q: name a technique widely used to detect birth defects ?``

> ``Intent: example``
> ``{'Question': 'name a technique widely used to detect birth defects',``
>  ``'QuestionIntent': 'example',``
>  ``'thing': 'a technique widely used to detect birth defects'}``
> ``___``
> ``Q: what is jane goodall known for ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is jane goodall known for',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'jane goodall known for'}``
> ``___``
> ``Q: what was the name of that popular song the creeps sang ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what was the name of that popular song the creeps sang',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the name',``
>  ``'thing': 'that popular song the creeps sang'}``
> ``___``
> ``Q: whose cupboard was bare ?``

> ``Intent: responsible_entity``
> ``{'Question': 'whose cupboard was bare',``
>  ``'QuestionIntent': 'responsible_entity',``
>  ``'thing': 'cupboard was bare'}``
> ``___``
> ``Q: when did amtrak begin operations ?``

> ``Intent: time``
> ``{'Question': 'when did amtrak begin operations',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'amtrak begin operations'}``
> ``___``
> ``Q: what letter is to the right of k on a typewriter keyboard ?``

> ``Intent: select_option``
> ``{'Question': 'what letter is to the right of k on a typewriter keyboard',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'letter',``
>  ``'property': 'to the right of k on a typewriter keyboard'}``
> ``___``
> ``Q: name the only extant trilogy of classical greek plays .``

> ``Intent: example``
> ``{'Question': 'name the only extant trilogy of classical greek plays .',``
>  ``'QuestionIntent': 'example',``
>  ``'thing': 'the only extant trilogy of classical greek plays'}``
> ``___``
> ``Q: can these be used for gas stove burner ?``

> ``Intent: confirm``
> ``{'Question': 'can these be used for gas stove burner',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'be used for gas stove burner'}``
> ``___``
> ``Q: what is dudley do-right 's horse 's name ?``

> ``Intent: retrieve_information``
> ``{'Question': "what is dudley do-right's horse's name",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': "dudley do-right's horse's name"}``
> ``___``
> ``Q: what explorers followed columbus to the americas ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what explorers followed columbus to the americas',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'explorers followed columbus to the americas'}``
> ``___``
> ``Q: is there a lag time after you take it out of the box before it starts to work ?``

> ``Intent: confirm``
> ``{'Question': 'is there a lag time after you take it out of the box before it '``
>              ``'starts to work',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'a lag time after you take it out of the box before it starts to '``
>               ``'work'}``
> ``___``
> ``Q: who is the voyager project manager ?``

> ``Intent: assign_entity``
> ``{'Question': 'who is the voyager project manager',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'is the voyager project manager'}``
> ``___``
> ``Q: who played al jolson in the jolson story ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who played al jolson in the jolson story',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'played al jols',``
>  ``'thing': 'in the jolson story'}``
> ``___``
> ``Q: what actor first portrayed james bond ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what actor first portrayed james bond',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'actor first portrayed james bond'}``
> ``___``
> ``Q: who created dennis the menace ?``

> ``Intent: assign_entity``
> ``{'Question': 'who created dennis the menace',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'created dennis the menace'}``
> ``___``
> ``Q: how do you get to the top of the eiffel tower ?``

> ``Intent: step_by_step``
> ``{'Question': 'how do you get to the top of the eiffel tower',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'you get top eiffel tower'}``
> ``___``
> ``Q: who is stein eriksen ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is stein eriksen',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is ste',``
>  ``'thing': 'eriksen'}``
> ``___``
> ``Q: when was the battle of hastings ?``

> ``Intent: time``
> ``{'Question': 'when was the battle of hastings',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the battle of hastings'}``
> ``___``
> ``Q: who lives at 24 sussex drive , ottawa ?``

> ``Intent: assign_entity``
> ``{'Question': 'who lives at 24 sussex drive  ottawa',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'lives at 24 sussex drive  ottawa'}``
> ``___``
> ``Q: when did the dow first reach ?``

> ``Intent: time``
> ``{'Question': 'when did the dow first reach',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the dow first reach'}``
> ``___``
> ``Q: what soap was touted as being `` for people who like people '' ?``

> ``Intent: describe_attribute``
> ``{'Question': "what soap was touted as being  for people who like people''",``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'soap w',``
>  ``'thing': 'touted as being  for people who like people'}``
> ``___``
> ``Q: name the operating system that runs on ibm-compatible machines . ?``

> ``Intent: example``
> ``{'Question': 'name the operating system that runs on ibm-compatible machines .',``
>  ``'QuestionIntent': 'example',``
>  ``'thing': 'the operating system that runs on ibm-compatible machines'}``
> ``___``
> ``Q: which is the wealthiest country in the world ?``

> ``Intent: select_option``
> ``{'Question': 'which is the wealthiest country in the world',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'is the wealthiest country in the world'}``
> ``___``
> ``Q: what is the difference between a median and a mean ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is the difference between a median and a mean',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the difference between a median and a mean'}``
> ``___``
> ``Q: who was the author of the famous fairy tale `` snow white and seven dwarfs '' ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the author of the famous fairy tale  snow white and '``
>              ``"seven dwarfs''",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the author',``
>  ``'thing': 'the famous fairy tale  snow white and seven dwarfs'}``
> ``___``
> ``Q: in what city is the headquarters of sinn fein ?``

> ``Intent: select_option``
> ``{'Question': 'in what city is the headquarters of sinn fein',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'city is the headquarters of sinn fein'}``
> ``___``
> ``Q: who wrote ` hamlet ' ?``

> ``Intent: assign_entity``
> ``{'Question': "who wrote  hamlet'",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'wrote  hamlet'}``
> ``___``
> ``Q: what are the nordic nations ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what are the nordic nations',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the nordic nations'}``
> ``___``
> ``Q: in which year was new zealand excluded from the anzus alliance ?``

> ``Intent: select_option``
> ``{'Question': 'in which year was new zealand excluded from the anzus alliance',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'in',``
>  ``'property': 'year was new zealand excluded from the anzus alliance'}``
> ``___``
> ``Q: does this pick up dust without blowing it out the bag ?``

> ``Intent: confirm``
> ``{'Question': 'does this pick up dust without blowing it out the bag',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'pick up dust without blowing it out the bag'}``
> ``___``
> ``Q: who comprised the now-defunct comic book team known as the champions ?``

> ``Intent: assign_entity``
> ``{'Question': 'who comprised the now-defunct comic book team known as the '``
>              ``'champions',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'comprised the now-defunct comic book team known as the '``
>               ``'champions'}``
> ``___``
> ``Q: who is king in alley oop 's home of moo ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who is king in alley oop's home of moo",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is king',``
>  ``'thing': "alley oop's home of moo"}``
> ``___``
> ``Q: what is california 's capital ?``

> ``Intent: retrieve_information``
> ``{'Question': "what is california's capital",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': "california's capital"}``
> ``___``
> ``Q: what country has the best defensive position in the board game diplomacy ?``

> ``Intent: place``
> ``{'Question': 'what country has the best defensive position in the board game '``
>              ``'diplomacy',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'has the best defensive position in the board game diplomacy'}``
> ``___``
> ``Q: how many fingers are used to draw a bow ?``

> ``Intent: quantity``
> ``{'Question': 'how many fingers are used to draw a bow',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'fingers are used to draw a bow'}``
> ``___``
> ``Q: who was the russian ambassador to hungary during the 1956 uprising ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the russian ambassador to hungary during the 1956 '``
>              ``'uprising',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the russian ambassador',``
>  ``'thing': 'hungary during the 1956 uprising'}``
> ``___``
> ``Q: name 11 famous martyrs .``

> ``Intent: example``
> ``{'Question': 'name 11 famous martyrs .',``
>  ``'QuestionIntent': 'example',``
>  ``'thing': '11 famous martyrs'}``
> ``___``
> ``Q: when was child labor abolished ?``

> ``Intent: time``
> ``{'Question': 'when was child labor abolished',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'child labor abolished'}``
> ``___``
> ``Q: what is a fear of weakness ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is a fear of weakness',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'a fear',``
>  ``'thing': 'weakness'}``
> ``___``
> ``Q: who are the presidents of mexico and indonesia ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who are the presidents of mexico and indonesia',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'are the presidents',``
>  ``'thing': 'mexico and indonesia'}``
> ``___``
> ``Q: what isps exist in the caribbean ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what isps exist in the caribbean',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'the caribbean',``
>  ``'thing': 'isps exist'}``
> ``___``
> ``Q: when did israel begin turning the gaza strip and jericho over to the plo ?``

> ``Intent: time``
> ``{'Question': 'when did israel begin turning the gaza strip and jericho over to '``
>              ``'the plo',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'israel begin turning the gaza strip and jericho over to the plo'}``
> ``___``
> ``Q: what does g.m.t. stand for ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what does g.m.t. stand for',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'g.m.t. stand for'}``
> ``___``
> ``Q: when was yemen reunified ?``

> ``Intent: time``
> ``{'Question': 'when was yemen reunified',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'yemen reunified'}``
> ``___``
> ``Q: can the cooking grate be removed from the ring ?``

> ``Intent: confirm``
> ``{'Question': 'can the cooking grate be removed from the ring',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'cooking grate be removed from the ring'}``
> ``___``
> ``Q: who was president of afghanistan in 1994 ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was president of afghanistan in 1994',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was president',``
>  ``'thing': 'afghanistan in 1994'}``
> ``___``
> ``Q: what country do the galapagos islands belong to ?``

> ``Intent: place``
> ``{'Question': 'what country do the galapagos islands belong to',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'the galapagos islands belong to'}``
> ``___``
> ``Q: what does ribavirin consist of ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what does ribavirin consist of',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'ribavirin consist of'}``
> ``___``
> ``Q: tell me about evil?``

> ``Intent: retrieve_information``
> ``{'Question': 'tell me about evil',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'evil'}``
> ``___``
> ``Q: what events happened january 26 , 1978 ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what events happened january 26  1978',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'events happened january 26  1978'}``
> ``___``
> ``Q: who won the battle of gettysburg ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who won the battle of gettysburg',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'w',``
>  ``'thing': 'the battle of gettysburg'}``
> ``___``
> ``Q: what polynesian people inhabit new zealand ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what polynesian people inhabit new zealand',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'polynesian people inhabit new zealand'}``
> ``___``
> ``Q: are these lead free ?``

> ``Intent: confirm``
> ``{'Question': 'are these lead free',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'lead free'}``
> ``___``
> ``Q: who is the president of stanford university ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is the president of stanford university',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is the president',``
>  ``'thing': 'stanford university'}``
> ``___``
> ``Q: when did thatcher become prime minister ?``

> ``Intent: time``
> ``{'Question': 'when did thatcher become prime minister',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'thatcher become prime minister'}``
> ``___``
> ``Q: what is the full name of the man who invented the multicolored game cube that has 42.3 quintillion potential combinations ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the full name of the man who invented the multicolored '``
>              ``'game cube that has 42.3 quintillion potential combinations',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the full name',``
>  ``'thing': 'the man who invented the multicolored game cube that has 42.3 '``
>           ``'quintillion potential combinations'}``
> ``___``
> ``Q: how many astronauts manned each project mercury flight ?``

> ``Intent: quantity``
> ``{'Question': 'how many astronauts manned each project mercury flight',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'astronauts manned each project mercury flight'}``
> ``___``
> ``Q: who was the founding member of the pink floyd band ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the founding member of the pink floyd band',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the founding member',``
>  ``'thing': 'the pink floyd band'}``
> ``___``
> ``Q: where is the abominable snowman said to wander ?``

> ``Intent: place``
> ``{'Question': 'where is the abominable snowman said to wander',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'the abominable snowman said to wander'}``
> ``___``
> ``Q: what state does martha stewart live in ?``

> ``Intent: place``
> ``{'Question': 'what state does martha stewart live in',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'martha stewart live in'}``
> ``___``
> ``Q: what is the largest snake in the world ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what is the largest snake in the world',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'the world',``
>  ``'thing': 'is the largest snake'}``
> ``___``
> ``Q: who created the monster in mary shelley 's novel frankenstein ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who created the monster in mary shelley's novel frankenstein",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'created the monster',``
>  ``'thing': "mary shelley's novel frankenstein"}``
> ``___``
> ``Q: how is a hydrogen bomb different from a nuclear bomb ?``

> ``Intent: unique_attributes``
> ``{'Question': 'how is a hydrogen bomb different from a nuclear bomb',``
>  ``'QuestionIntent': 'unique_attributes',``
>  ``'object': 'a nuclear bomb',``
>  ``'subject': 'a hydrogen bomb'}``
> ``___``
> ``Q: how much is bitcoin worth?``

> ``Intent: quantity``
> ``{'Question': 'how much is bitcoin worth',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'is bitcoin worth'}``
> ``___``
> ``Q: how many years is johnnie walker black label aged ?``

> ``Intent: quantity``
> ``{'Question': 'how many years is johnnie walker black label aged',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'years is johnnie walker black label aged'}``
> ``___``
> ``Q: in what olympic games did nadia comaneci become popular ?``

> ``Intent: select_option``
> ``{'Question': 'in what olympic games did nadia comaneci become popular',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'olympic games did nadia comaneci become popular'}``
> ``___``
> ``Q: what time of day did emperor hirohito die ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what time of day did emperor hirohito die',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'time of day',``
>  ``'thing': 'emperor hirohito die'}``
> ``___``
> ``Q: what are bear and bull markets ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what are bear and bull markets',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'bear and bull markets'}``
> ``___``
> ``Q: what is the name of the managing director of apricot computer ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the name of the managing director of apricot computer',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the name',``
>  ``'thing': 'the managing director of apricot computer'}``
> ``___``
> ``Q: when was the triangle shirtwaist fire ?``

> ``Intent: time``
> ``{'Question': 'when was the triangle shirtwaist fire',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the triangle shirtwaist fire'}``
> ``___``
> ``Q: what is being done about the millennium bug ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is being done about the millennium bug',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'being done about the millennium bug'}``
> ``___``
> ``Q: who shot and killed himself while painting wheatfield with crows ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who shot and killed himself while painting wheatfield with crows',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'shot and killed himself while painting wheatfield',``
>  ``'thing': 'crows'}``
> ``___``
> ``Q: name the largest country in south america .``

> ``Intent: example``
> ``{'Question': 'name the largest country in south america .',``
>  ``'QuestionIntent': 'example',``
>  ``'thing': 'the largest country in south america'}``
> ``___``
> ``Q: what types of water pollution are there ?``

> ``Intent: relate_attributes``
> ``{'Question': 'what types of water pollution are there',``
>  ``'QuestionIntent': 'relate_attributes',``
>  ``'property': 'water pollution are there',``
>  ``'thing': 'types'}``
> ``___``
> ``Q: how many double-word-score spaces are there on a scrabble crossword game board ?``

> ``Intent: quantity``
> ``{'Question': 'how many double-word-score spaces are there on a scrabble '``
>              ``'crossword game board',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'double-word-score spaces are there on a scrabble crossword game '``
>           ``'board'}``
> ``___``
> ``Q: will you die?``

> ``Intent: query_action``
> ``{'Question': 'will you die', 'QuestionIntent': 'query_action', 'action': 'die'}``
> ``___``
> ``Q: what is white chocolate ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is white chocolate',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'white chocolate'}``
> ``___``
> ``Q: how do chickens have baby chicks ?``

> ``Intent: step_by_step``
> ``{'Question': 'how do chickens have baby chicks',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'chickens baby chicks'}``
> ``___``
> ``Q: name the vessel used by the atari force in the dc comics .``

> ``Intent: example``
> ``{'Question': 'name the vessel used by the atari force in the dc comics .',``
>  ``'QuestionIntent': 'example',``
>  ``'thing': 'the vessel used by the atari force in the dc comics'}``
> ``___``
> ``Q: what does the georgetown `` hoya '' mean ?``

> ``Intent: retrieve_information``
> ``{'Question': "what does the georgetown  hoya'' mean",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': "the georgetown  hoya'' mean"}``
> ``___``
> ``Q: what is the filmmakers collabrative ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is the filmmakers collabrative',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the filmmakers collabrative'}``
> ``___``
> ``Q: when is the tulip festival in michigan ?``

> ``Intent: time``
> ``{'Question': 'when is the tulip festival in michigan',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the tulip festival in michigan'}``
> ``___``
> ``Q: what type of food makes you fat ?``

> ``Intent: relate_attributes``
> ``{'Question': 'what type of food makes you fat',``
>  ``'QuestionIntent': 'relate_attributes',``
>  ``'property': 'food makes you fat',``
>  ``'thing': 'type'}``
> ``___``
> ``Q: how many months does a normal human pregnancy last ?``

> ``Intent: quantity``
> ``{'Question': 'how many months does a normal human pregnancy last',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'months does a normal human pregnancy last'}``
> ``___``
> ``Q: what u.s. state is fort knox in ?``

> ``Intent: place``
> ``{'Question': 'what u.s. state is fort knox in',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'fort knox in'}``
> ``___``
> ``Q: what was the name of the cook on rawhide ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what was the name of the cook on rawhide',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the name',``
>  ``'thing': 'the cook on rawhide'}``
> ``___``
> ``Q: what is the kashmir issue ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is the kashmir issue',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the kashmir issue'}``
> ``___``
> ``Q: what author landed a 468-pound marlin without harness in the early 193 's ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what author landed a 468-pound marlin without harness in the '``
>              ``"early 193's",``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': "without harness in the early 193's",``
>  ``'thing': 'author landed a 468-pound marl'}``
> ``___``
> ``Q: who shared a new york city apartment with roger maris the year he hit 61 home runs ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who shared a new york city apartment with roger maris the year '``
>              ``'he hit 61 home runs',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'shared a new york city apartment',``
>  ``'thing': 'roger maris the year he hit 61 home runs'}``
> ``___``
> ``Q: when was the first flush toilet invented ?``

> ``Intent: time``
> ``{'Question': 'when was the first flush toilet invented',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the first flush toilet invented'}``
> ``___``
> ``Q: would this work with the whirlpool duet sports front load washer and dryers ?``

> ``Intent: confirm``
> ``{'Question': 'would this work with the whirlpool duet sports front load washer '``
>              ``'and dryers',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'work with the whirlpool duet sports front load washer and '``
>               ``'dryers'}``
> ``___``
> ``Q: can this model 1 cubic handle a king size sheet set ?``

> ``Intent: confirm``
> ``{'Question': 'can this model 1 cubic handle a king size sheet set',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'model 1 cubic handle a king size sheet set'}``
> ``___``
> ``Q: why do heavier objects travel downhill faster ?``

> ``Intent: explanation``
> ``{'Question': 'why do heavier objects travel downhill faster',``
>  ``'QuestionIntent': 'explanation',``
>  ``'statement': 'heavier objects travel downhill faster'}``
> ``___``
> ``Q: who graced the airwaves with such pearls as `` do ya lo-o-ove me ? get naked , baby ! '' ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who graced the airwaves with such pearls as  do ya lo-o-ove me  '``
>              ``"get naked  baby !''",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'graced the airwaves',``
>  ``'thing': 'such pearls as  do ya lo-o-ove me  get naked  baby'}``
> ``___``
> ``Q: where can i find a list of `` classic '' books 5th and 6th graders should read ?``

> ``Intent: place``
> ``{'Question': "where can i find a list of  classic'' books 5th and 6th graders "``
>              ``'should read',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': "can i find a list of  classic'' books 5th and 6th graders should "``
>           ``'read'}``
> ``___``
> ``Q: what crop failure caused the irish famine ?``

> ``Intent: causal_attribute``
> ``{'Question': 'what crop failure caused the irish famine',``
>  ``'QuestionIntent': 'causal_attribute',``
>  ``'effect': 'the irish famine',``
>  ``'thing': 'crop failure'}``
> ``___``
> ``Q: who is ishmael in moby dick ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is ishmael in moby dick',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is ishmael',``
>  ``'thing': 'moby dick'}``
> ``___``
> ``Q: how can i register my website in yahoo for free ?``

> ``Intent: step_by_step``
> ``{'Question': 'how can i register my website in yahoo for free',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'register my website yahoo free'}``
> ``___``
> ``Q: what is the difference between classical conditioning and operant conditioning ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is the difference between classical conditioning and '``
>              ``'operant conditioning',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the difference between classical conditioning and operant '``
>           ``'conditioning'}``
> ``___``
> ``Q: who is henry butler ?``

> ``Intent: assign_entity``
> ``{'Question': 'who is henry butler',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'is henry butler'}``
> ``___``
> ``Q: what kind of file has the extension .dbf ?``

> ``Intent: select_option``
> ``{'Question': 'what kind of file has the extension .dbf',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'kind of file',``
>  ``'property': 'the extension .dbf'}``
> ``___``
> ``Q: what killed bob marley ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what killed bob marley',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'killed bob marley'}``
> ``___``
> ``Q: who was scrooge 's dead partner in dickens 's a christmas carol ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who was scrooge's dead partner in dickens's a christmas carol",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': "was scrooge's dead partner",``
>  ``'thing': "dickens's a christmas carol"}``
> ``___``
> ``Q: are they made in the usa ?``

> ``Intent: confirm``
> ``{'Question': 'are they made in the usa',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'made in the usa'}``
> ``___``
> ``Q: which of the following men was not married to rita hayworth ?``

> ``Intent: select_option``
> ``{'Question': 'which of the following men was not married to rita hayworth',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'of the following men was not married to rita hayworth'}``
> ``___``
> ``Q: does this fit the model 89q ?``

> ``Intent: confirm``
> ``{'Question': 'does this fit the model 89q',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'fit the model 89q'}``
> ``___``
> ``Q: when was calypso music invented ?``

> ``Intent: time``
> ``{'Question': 'when was calypso music invented',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'calypso music invented'}``
> ``___``
> ``Q: what dummy received an honorary degree from northwestern university ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what dummy received an honorary degree from northwestern '``
>              ``'university',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'northwestern university',``
>  ``'thing': 'dummy received an honorary degree'}``
> ``___``
> ``Q: who created the fantastic four , hulk , and thor ?``

> ``Intent: assign_entity``
> ``{'Question': 'who created the fantastic four  hulk  and thor',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'created the fantastic four  hulk  and thor'}``
> ``___``
> ``Q: can it be wall mounted ?``

> ``Intent: hability_check``
> ``{'Question': 'can it be wall mounted',``
>  ``'QuestionIntent': 'hability_check',``
>  ``'hability': 'wall mounted',``
>  ``'thing': 'it'}``
> ``___``
> ``Q: who seized power from milton obote in 1971 ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who seized power from milton obote in 1971',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'seized power from milt',``
>  ``'thing': 'obote in 1971'}``
> ``___``
> ``Q: what is spumante ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is spumante',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'spumante'}``
> ``___``
> ``Q: could this be used outside in a enclosed patio and work accurately throughout the seasons ?``

> ``Intent: confirm``
> ``{'Question': 'could this be used outside in a enclosed patio and work '``
>              ``'accurately throughout the seasons',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'be used outside in a enclosed patio and work accurately '``
>               ``'throughout the seasons'}``
> ``___``
> ``Q: what is the plural of gulf ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the plural of gulf',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the plural',``
>  ``'thing': 'gulf'}``
> ``___``
> ``Q: who created the world wide web , www ?``

> ``Intent: assign_entity``
> ``{'Question': 'who created the world wide web  www',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'created the world wide web  www'}``
> ``___``
> ``Q: what is the origin of the surname of braun ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the origin of the surname of braun',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the origin',``
>  ``'thing': 'the surname of braun'}``
> ``___``
> ``Q: who is count cinzano ?``

> ``Intent: assign_entity``
> ``{'Question': 'who is count cinzano',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'is count cinzano'}``
> ``___``
> ``Q: who markets spaghetti-o 's ?``

> ``Intent: assign_entity``
> ``{'Question': "who markets spaghetti-o's",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': "markets spaghetti-o's"}``
> ``___``
> ``Q: who played the title role in my favorite martian ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who played the title role in my favorite martian',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'played the title role',``
>  ``'thing': 'my favorite martian'}``
> ``___``
> ``Q: when did cnn go on the air ?``

> ``Intent: time``
> ``{'Question': 'when did cnn go on the air',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'cnn go on the air'}``
> ``___``
> ``Q: can these be recycled some way ?``

> ``Intent: confirm``
> ``{'Question': 'can these be recycled some way',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'be recycled some way'}``
> ``___``
> ``Q: why are electric cars less efficient in the northeast than in california ?``

> ``Intent: explanation``
> ``{'Question': 'why are electric cars less efficient in the northeast than in '``
>              ``'california',``
>  ``'QuestionIntent': 'explanation',``
>  ``'statement': 'electric cars less efficient in the northeast than in '``
>               ``'california'}``
> ``___``
> ``Q: who directed `` jaws '' ?``

> ``Intent: assign_entity``
> ``{'Question': "who directed  jaws''",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'directed  jaws'}``
> ``___``
> ``Q: why is poop sometimes different colors ?``

> ``Intent: explanation``
> ``{'Question': 'why is poop sometimes different colors',``
>  ``'QuestionIntent': 'explanation',``
>  ``'statement': 'poop sometimes different colors'}``
> ``___``
> ``Q: where is the orinoco ?``

> ``Intent: place``
> ``{'Question': 'where is the orinoco',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'the orinoco'}``
> ``___``
> ``Q: when was the internal combustion engine developed ?``

> ``Intent: time``
> ``{'Question': 'when was the internal combustion engine developed',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the internal combustion engine developed'}``
> ``___``
> ``Q: when was richard nixon born ?``

> ``Intent: time``
> ``{'Question': 'when was richard nixon born',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'richard nixon born'}``
> ``___``
> ``Q: how do they find or choose witnesses to an execution ?``

> ``Intent: step_by_step``
> ``{'Question': 'how do they find or choose witnesses to an execution',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'they find or choose witnesses execution'}``
> ``___``
> ``Q: when will jean aeul publish her next book ?``

> ``Intent: time``
> ``{'Question': 'when will jean aeul publish her next book',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'jean aeul publish her next book'}``
> ``___``
> ``Q: does it have a backlight ?``

> ``Intent: property_check``
> ``{'Question': 'does it have a backlight',``
>  ``'QuestionIntent': 'property_check',``
>  ``'property': 'a backlight'}``
> ``___``
> ``Q: what age followed the bronze age ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what age followed the bronze age',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'age followed the bronze age'}``
> ``___``
> ``Q: what breed of dog was the `` little rascals '' dog ?``

> ``Intent: relate_attributes``
> ``{'Question': "what breed of dog was the  little rascals'' dog",``
>  ``'QuestionIntent': 'relate_attributes',``
>  ``'property': "dog was the  little rascals'' dog",``
>  ``'thing': 'breed'}``
> ``___``
> ``Q: how many colleges are in wyoming ?``

> ``Intent: quantity``
> ``{'Question': 'how many colleges are in wyoming',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'colleges are in wyoming'}``
> ``___``
> ``Q: who was known as the time master in comic books ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was known as the time master in comic books',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was known as the time master',``
>  ``'thing': 'comic books'}``
> ``___``
> ``Q: what 's the olympic motto ?``

> ``Intent: retrieve_information``
> ``{'Question': "what's the olympic motto",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 's the olympic motto'}``
> ``___``
> ``Q: what are the top ten most common girl names in the us ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what are the top ten most common girl names in the us',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the top ten most common girl names in the us'}``
> ``___``
> ``Q: when was the brandenburg gate in berlin built ?``

> ``Intent: time``
> ``{'Question': 'when was the brandenburg gate in berlin built',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the brandenburg gate in berlin built'}``
> ``___``
> ``Q: how many hostages were killed in the entebbe raid ?``

> ``Intent: quantity``
> ``{'Question': 'how many hostages were killed in the entebbe raid',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'hostages were killed in the entebbe raid'}``
> ``___``
> ``Q: what is the use of a 24-hour clock instead of a 12-hour clock ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the use of a 24-hour clock instead of a 12-hour clock',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the use',``
>  ``'thing': 'a 24-hour clock instead of a 12-hour clock'}``
> ``___``
> ``Q: who was the actor who played sam in the movie casablanca ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the actor who played sam in the movie casablanca',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the actor',``
>  ``'thing': 'played sam in the movie casablanca'}``
> ``___``
> ``Q: who is the creator of `` the muppets '' ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who is the creator of  the muppets''",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is the creator',``
>  ``'thing': 'the muppets'}``
> ``___``
> ``Q: what sprawling u.s. state boasts the most airports ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what sprawling u.s. state boasts the most airports',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'sprawling u.s. state boasts the most airports'}``
> ``___``
> ``Q: who was camp david named for ?``

> ``Intent: assign_entity``
> ``{'Question': 'who was camp david named for',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'was camp david named for'}``
> ``___``
> ``Q: when did humans first begin to write history seriously ?``

> ``Intent: time``
> ``{'Question': 'when did humans first begin to write history seriously',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'humans first begin to write history seriously'}``
> ``___``
> ``Q: what is the daily requirement of folic acid for an expectant mother ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the daily requirement of folic acid for an expectant '``
>              ``'mother',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the daily requirement',``
>  ``'thing': 'folic acid for an expectant mother'}``
> ``___``
> ``Q: who co-starred with julie andrews in mary poppins ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who co-starred with julie andrews in mary poppins',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'co-starred',``
>  ``'thing': 'julie andrews in mary poppins'}``
> ``___``
> ``Q: who is the current prime minister and president of russia ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is the current prime minister and president of russia',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is the current prime minister and president',``
>  ``'thing': 'russia'}``
> ``___``
> ``Q: who is the man behind the pig-the man who pulls the strings and speaks for miss piggy ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is the man behind the pig-the man who pulls the strings and '``
>              ``'speaks for miss piggy',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is the man behind the pig-the man',``
>  ``'thing': 'pulls the strings and speaks for miss piggy'}``
> ``___``
> ``Q: what country did the nazis occupy for ? .``

> ``Intent: place``
> ``{'Question': 'what country did the nazis occupy for  .',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'the nazis occupy for'}``
> ``___``
> ``Q: who retired with 755 home runs to his credit ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who retired with 755 home runs to his credit',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'retired',``
>  ``'thing': '755 home runs to his credit'}``
> ``___``
> ``Q: where can i buy movies on videotape online ?``

> ``Intent: place``
> ``{'Question': 'where can i buy movies on videotape online',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'can i buy movies on videotape online'}``
> ``___``
> ``Q: what russian seaport has a name meaning `` lord of the east '' ?``

> ``Intent: select_option``
> ``{'Question': "what russian seaport has a name meaning  lord of the east''",``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'russian seaport',``
>  ``'property': 'a name meaning  lord of the east'}``
> ``___``
> ``Q: who portrayed sherlock holmes in 14 films between 1939 and 1946 ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who portrayed sherlock holmes in 14 films between 1939 and 1946',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'portrayed sherlock holmes',``
>  ``'thing': '14 films between 1939 and 1946'}``
> ``___``
> ``Q: what facial feature typically contains about 55 hairs ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what facial feature typically contains about 55 hairs',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'facial feature typically contains about 55 hairs'}``
> ``___``
> ``Q: who was the captain of the tanker , exxon valdez , involved in the oil spill in prince william sound , alaska , 1989 ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the captain of the tanker  exxon valdez  involved in the '``
>              ``'oil spill in prince william sound  alaska  1989',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the capta',``
>  ``'thing': 'of the tanker  exxon valdez  involved in the oil spill in prince '``
>           ``'william sound  alaska  1989'}``
> ``___``
> ``Q: what 's the only work by michelangelo that bears his signature ?``

> ``Intent: select_option``
> ``{'Question': "what's the only work by michelangelo that bears his signature",``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 's the only work by michelangelo that bears h',``
>  ``'property': 'signature'}``
> ``___``
> ``Q: who killed more people , hitler or stalin ?``

> ``Intent: assign_entity``
> ``{'Question': 'who killed more people  hitler or stalin',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'killed more people  hitler or stalin'}``
> ``___``
> ``Q: where do rocks come from ?``

> ``Intent: place``
> ``{'Question': 'where do rocks come from',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'rocks come from'}``
> ``___``
> ``Q: are kids dumb ?``

> ``Intent: confirm``
> ``{'Question': 'are kids dumb',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'kids dumb'}``
> ``___``
> ``Q: what board game does a `` wood-pusher '' play poorly ?``

> ``Intent: describe_attribute``
> ``{'Question': "what board game does a  wood-pusher'' play poorly",``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'board game',``
>  ``'thing': "a  wood-pusher'' play poorly"}``
> ``___``
> ``Q: who was the first doctor to successfully transplant a liver ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the first doctor to successfully transplant a liver',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the first doctor',``
>  ``'thing': 'successfully transplant a liver'}``
> ``___``
> ``Q: where does buzz aldrin want to build a permanent , manned space station ?``

> ``Intent: place``
> ``{'Question': 'where does buzz aldrin want to build a permanent  manned space '``
>              ``'station',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'buzz aldrin want to build a permanent  manned space station'}``
> ``___``
> ``Q: what was the claim to fame of king camp gillette ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what was the claim to fame of king camp gillette',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the claim to fame',``
>  ``'thing': 'king camp gillette'}``
> ``___``
> ``Q: where does barney rubble go to work after he drops fred off in the `` flintstones '' cartoon series ?``

> ``Intent: place``
> ``{'Question': 'where does barney rubble go to work after he drops fred off in '``
>              ``"the  flintstones'' cartoon series",``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'barney rubble go to work after he drops fred off in the  '``
>           ``"flintstones'' cartoon series"}``
> ``___``
> ``Q: what is a fear of bees ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is a fear of bees',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'a fear',``
>  ``'thing': 'bees'}``
> ``___``
> ``Q: who is the father of the computer ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is the father of the computer',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is the father',``
>  ``'thing': 'the computer'}``
> ``___``
> ``Q: who is the current un secretary general ?``

> ``Intent: assign_entity``
> ``{'Question': 'who is the current un secretary general',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'is the current un secretary general'}``
> ``___``
> ``Q: who was the author of the novel `` far from the madding crowd '' ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who was the author of the novel  far from the madding crowd''",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the author',``
>  ``'thing': 'the novel  far from the madding crowd'}``
> ``___``
> ``Q: can this filter be used under a sink ?``

> ``Intent: confirm``
> ``{'Question': 'can this filter be used under a sink',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'filter be used under a sink'}``
> ``___``
> ``Q: who sings the song `` drink to me with thine eyes '' by ben johnson ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who sings the song  drink to me with thine eyes'' by ben johnson",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'sings the song  drink',``
>  ``'thing': "me with thine eyes'' by ben johnson"}``
> ``___``
> ``Q: how much was the minimum wage in 1991 ?``

> ``Intent: quantity``
> ``{'Question': 'how much was the minimum wage in 1991',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'was the minimum wage in 1991'}``
> ``___``
> ``Q: what is the deepest area of the arctic ocean ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the deepest area of the arctic ocean',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the deepest area',``
>  ``'thing': 'the arctic ocean'}``
> ``___``
> ``Q: who made stonehenge ?``

> ``Intent: assign_entity``
> ``{'Question': 'who made stonehenge',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'made stonehenge'}``
> ``___``
> ``Q: who wrote nn dt nnp nnp '' ?``

> ``Intent: assign_entity``
> ``{'Question': "who wrote nn dt nnp nnp''",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'wrote nn dt nnp nnp'}``
> ``___``
> ``Q: why doesn 't www.answers.com have any answers to my questions ?``

> ``Intent: explanation``
> ``{'Question': "why doesn't www.answers.com have any answers to my questions",``
>  ``'QuestionIntent': 'explanation',``
>  ``'statement': 'www.answers.com have any answers to my questions'}``
> ``___``
> ``Q: woodrow wilson served as president of what university ?``

> ``Intent: unknown``
> ``{'Question': 'woodrow wilson served as president of what university',``
>  ``'QuestionIntent': 'unknown'}``
> ``___``
> ``Q: what is the purpose of a car bra ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the purpose of a car bra',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the purpose',``
>  ``'thing': 'a car bra'}``
> ``___``
> ``Q: does this hose have one ?``

> ``Intent: confirm``
> ``{'Question': 'does this hose have one',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'hose have one'}``
> ``___``
> ``Q: what is the meaning of jesus ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the meaning of jesus',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the meaning',``
>  ``'thing': 'jesus'}``
> ``___``
> ``Q: who is the worst us president ever ?``

> ``Intent: assign_entity``
> ``{'Question': 'who is the worst us president ever',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'is the worst us president ever'}``
> ``___``
> ``Q: who was the first american world chess champion ?``

> ``Intent: assign_entity``
> ``{'Question': 'who was the first american world chess champion',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'was the first american world chess champion'}``
> ``___``
> ``Q: who is the leader of india ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is the leader of india',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is the leader',``
>  ``'thing': 'india'}``
> ``___``
> ``Q: where is procter & gamble headquartered in the u.s. ?``

> ``Intent: place``
> ``{'Question': 'where is procter & gamble headquartered in the u.s.',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'procter & gamble headquartered in the u.s'}``
> ``___``
> ``Q: what company tabulates the ballots in voting for the academy awards ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what company tabulates the ballots in voting for the academy '``
>              ``'awards',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'voting for the academy awards',``
>  ``'thing': 'company tabulates the ballots'}``
> ``___``
> ``Q: who is john macarthur , 1767-1834 ?``

> ``Intent: assign_entity``
> ``{'Question': 'who is john macarthur  1767-1834',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'is john macarthur  1767-1834'}``
> ``___``
> ``Q: what was the price of varian associates ' vacuum products division ?``

> ``Intent: describe_attribute``
> ``{'Question': "what was the price of varian associates' vacuum products "``
>              ``'division',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the price',``
>  ``'thing': "varian associates' vacuum products division"}``
> ``___``
> ``Q: who said `` the only thing we have to fear is fear itself '' ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who said  the only thing we have to fear is fear itself''",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'said  the only thing we have',``
>  ``'thing': 'fear is fear itself'}``
> ``___``
> ``Q: what stereo manufacturer is `` slightly ahead of its time '' ?``

> ``Intent: select_option``
> ``{'Question': "what stereo manufacturer is  slightly ahead of its time''",``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'stereo manufacturer',``
>  ``'property': 'slightly ahead of its time'}``
> ``___``
> ``Q: what is the highest peak in africa ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what is the highest peak in africa',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'africa',``
>  ``'thing': 'is the highest peak'}``
> ``___``
> ``Q: what plant has the largest seed ?``

> ``Intent: select_option``
> ``{'Question': 'what plant has the largest seed',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'plant',``
>  ``'property': 'the largest seed'}``
> ``___``
> ``Q: where is trinidad ?``

> ``Intent: place``
> ``{'Question': 'where is trinidad',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'trinidad'}``
> ``___``
> ``Q: what time are we leaving ?``

> ``Intent: time``
> ``{'Question': 'what time are we leaving',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'we leaving'}``
> ``___``
> ``Q: what is the busiest air travel season ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is the busiest air travel season',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the busiest air travel season'}``
> ``___``
> ``Q: what film marked robert redford 's directorial debut ?``

> ``Intent: retrieve_information``
> ``{'Question': "what film marked robert redford's directorial debut",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': "film marked robert redford's directorial debut"}``
> ``___``
> ``Q: when was general manuel noriega ousted as the leader of panama and turned over to u.s. authorities ?``

> ``Intent: time``
> ``{'Question': 'when was general manuel noriega ousted as the leader of panama '``
>              ``'and turned over to u.s. authorities',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'general manuel noriega ousted as the leader of panama and turned '``
>           ``'over to u.s. authorities'}``
> ``___``
> ``Q: what russian city boasts the hermitage museum ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what russian city boasts the hermitage museum',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'russian city boasts the hermitage museum'}``
> ``___``
> ``Q: which city has the oldest relationship as a sister�city with los angeles ?``

> ``Intent: select_option``
> ``{'Question': 'which city has the oldest relationship as a sister�city with los '``
>              ``'angeles',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'city has the oldest relationship as a sister�city with los angeles'}``
> ``___``
> ``Q: how is easter sunday 's date determined ?``

> ``Intent: step_by_step``
> ``{'Question': "how is easter sunday's date determined",``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': "easter sunday's date determined"}``
> ``___``
> ``Q: who are the nomadic hunting and gathering tribe of the kalahari desert in africa ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who are the nomadic hunting and gathering tribe of the kalahari '``
>              ``'desert in africa',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'are the nomadic hunting and gathering tribe',``
>  ``'thing': 'the kalahari desert in africa'}``
> ``___``
> ``Q: who commanded the french forces at the battle of orleans ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who commanded the french forces at the battle of orleans',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'commanded the french forces at the battle',``
>  ``'thing': 'orleans'}``
> ``___``
> ``Q: where is the kentucky horse park located ?``

> ``Intent: place``
> ``{'Question': 'where is the kentucky horse park located',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'the kentucky horse park'}``
> ``___``
> ``Q: in what area of the world was the six day war fought ?``

> ``Intent: select_option``
> ``{'Question': 'in what area of the world was the six day war fought',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'area of the world was the six day war fought'}``
> ``___``
> ``Q: does it have screens in place where the vents are to prevent lint from blowing out of the vent holes ?``

> ``Intent: property_check``
> ``{'Question': 'does it have screens in place where the vents are to prevent '``
>              ``'lint from blowing out of the vent holes',``
>  ``'QuestionIntent': 'property_check',``
>  ``'property': 'screens in place where the vents are to prevent lint from '``
>              ``'blowing out of the vent holes'}``
> ``___``
> ``Q: what year did germany sign its nonaggression pact with the soviet union ?``

> ``Intent: time``
> ``{'Question': 'what year did germany sign its nonaggression pact with the '``
>              ``'soviet union',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'germany sign its nonaggression pact with the soviet union'}``
> ``___``
> ``Q: whom did friz freleng add to the warner bros. cartoon ranks ?``

> ``Intent: responsible_entity``
> ``{'Question': 'whom did friz freleng add to the warner bros. cartoon ranks',``
>  ``'QuestionIntent': 'responsible_entity',``
>  ``'thing': 'did friz freleng add to the warner bros. cartoon ranks'}``
> ``___``
> ``Q: when did world war i start ?``

> ``Intent: time``
> ``{'Question': 'when did world war i start',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'world war i start'}``
> ``___``
> ``Q: what gaming devices were dubbed `` mississippi marbles '' and `` memphis dominoes '' ?``

> ``Intent: describe_attribute``
> ``{'Question': "what gaming devices were dubbed  mississippi marbles'' and  "``
>              ``"memphis dominoes''",``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'gaming devices',``
>  ``'thing': "dubbed  mississippi marbles'' and  memphis dominoes"}``
> ``___``
> ``Q: when was the congress of vienna ?``

> ``Intent: time``
> ``{'Question': 'when was the congress of vienna',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the congress of vienna'}``
> ``___``
> ``Q: how many innings are there in a regulation softball game ?``

> ``Intent: quantity``
> ``{'Question': 'how many innings are there in a regulation softball game',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'innings are there in a regulation softball game'}``
> ``___``
> ``Q: who is the prophet of medina ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is the prophet of medina',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is the prophet',``
>  ``'thing': 'medina'}``
> ``___``
> ``Q: what wrestling star became `` the incredible hulk '' ?``

> ``Intent: retrieve_information``
> ``{'Question': "what wrestling star became  the incredible hulk''",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'wrestling star became  the incredible hulk'}``
> ``___``
> ``Q: who invented batteries ?``

> ``Intent: assign_entity``
> ``{'Question': 'who invented batteries',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'invented batteries'}``
> ``___``
> ``Q: who spoke the only word in mel brooks 's silent movie ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who spoke the only word in mel brooks's silent movie",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'spoke the only word',``
>  ``'thing': "mel brooks's silent movie"}``
> ``___``
> ``Q: when was the bill of rights ratified ?``

> ``Intent: time``
> ``{'Question': 'when was the bill of rights ratified',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the bill of rights ratified'}``
> ``___``
> ``Q: what does the name gina mean ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what does the name gina mean',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the name gina mean'}``
> ``___``
> ``Q: name the scar-faced bounty hunter of the old west .``

> ``Intent: example``
> ``{'Question': 'name the scar-faced bounty hunter of the old west .',``
>  ``'QuestionIntent': 'example',``
>  ``'thing': 'the scar-faced bounty hunter of the old west'}``
> ``___``
> ``Q: when did gothic art and architecture flourish ?``

> ``Intent: time``
> ``{'Question': 'when did gothic art and architecture flourish',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'gothic art and architecture flourish'}``
> ``___``
> ``Q: what is the amish religion ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is the amish religion',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the amish religion'}``
> ``___``
> ``Q: who founded the people 's temple commune ?``

> ``Intent: assign_entity``
> ``{'Question': "who founded the people's temple commune",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': "founded the people's temple commune"}``
> ``___``
> ``Q: who was the secretary of war in the civil war during the battle of gettysburg ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the secretary of war in the civil war during the battle '``
>              ``'of gettysburg',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the secretary',``
>  ``'thing': 'war in the civil war during the battle of gettysburg'}``
> ``___``
> ``Q: who was the most famous food editor of the new york times ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the most famous food editor of the new york times',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the most famous food editor',``
>  ``'thing': 'the new york times'}``
> ``___``
> ``Q: did you know that dogs are animals?``

> ``Intent: query_past_action``
> ``{'Question': 'did you know that dogs are animals',``
>  ``'QuestionIntent': 'query_past_action',``
>  ``'action': 'know that dogs are animals'}``
> ``___``
> ``Q: what is an isthmus ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is an isthmus',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'an isthmus'}``
> ``___``
> ``Q: what are some tips for building a fire in a fireplace ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what are some tips for building a fire in a fireplace',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'are some tips',``
>  ``'thing': 'building a fire in a fireplace'}``
> ``___``
> ``Q: who was the first woman golfer to earn a million ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the first woman golfer to earn a million',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the first woman golfer',``
>  ``'thing': 'earn a million'}``
> ``___``
> ``Q: how many dots make up the symbol for `` because '' ?``

> ``Intent: quantity``
> ``{'Question': "how many dots make up the symbol for  because''",``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'dots make up the symbol for  because'}``
> ``___``
> ``Q: how many holes are there in a tenpin bowling ball ?``

> ``Intent: quantity``
> ``{'Question': 'how many holes are there in a tenpin bowling ball',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'holes are there in a tenpin bowling ball'}``
> ``___``
> ``Q: who wrote the night of the iguana ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who wrote the night of the iguana',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'wrote the night',``
>  ``'thing': 'the iguana'}``
> ``___``
> ``Q: how many inches over six feet is the venus de milo ?``

> ``Intent: quantity``
> ``{'Question': 'how many inches over six feet is the venus de milo',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'inches over six feet is the venus de milo'}``
> ``___``
> ``Q: who is always trying to get the rent from andy capp ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is always trying to get the rent from andy capp',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is always trying',``
>  ``'thing': 'get the rent from andy capp'}``
> ``___``
> ``Q: who wrote the book , `` the grinch who stole christmas '' ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who wrote the book   the grinch who stole christmas''",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'wrote the book   the grinch',``
>  ``'thing': 'stole christmas'}``
> ``___``
> ``Q: who was the lawyer for randy steven craft ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the lawyer for randy steven craft',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the lawyer',``
>  ``'thing': 'randy steven craft'}``
> ``___``
> ``Q: what was the first domesticated bird ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what was the first domesticated bird',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the first domesticated bird'}``
> ``___``
> ``Q: what makes hamburgers taste like steakburgers ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what makes hamburgers taste like steakburgers',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'makes hamburgers taste like steakburgers'}``
> ``___``
> ``Q: can you verify the dimensions for me ?``

> ``Intent: hability_check``
> ``{'Question': 'can you verify the dimensions for me',``
>  ``'QuestionIntent': 'hability_check',``
>  ``'hability': 'dimensions for me',``
>  ``'thing': 'you verify'}``
> ``___``
> ``Q: how did jayne mansfield die ?``

> ``Intent: explanation``
> ``{'Question': 'how did jayne mansfield die',``
>  ``'QuestionIntent': 'explanation',``
>  ``'statement': 'jayne mansfield die'}``
> ``___``
> ``Q: who was the lead actress in the movie ` sleepless in seattle ' ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who was the lead actress in the movie  sleepless in seattle'",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the lead actress',``
>  ``'thing': 'the movie  sleepless in seattle'}``
> ``___``
> ``Q: what are some of the significant historical events of the 1990s ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what are some of the significant historical events of the 1990s',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'some',``
>  ``'thing': 'the significant historical events of the 1990s'}``
> ``___``
> ``Q: what makes a clitoris sensitive ?``

> ``Intent: select_option``
> ``{'Question': 'what makes a clitoris sensitive',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'makes a clitor',``
>  ``'property': 'sensitive'}``
> ``___``
> ``Q: who invented the wonderbra ?``

> ``Intent: assign_entity``
> ``{'Question': 'who invented the wonderbra',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'invented the wonderbra'}``
> ``___``
> ``Q: what is a fear of sleep ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is a fear of sleep',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'a fear',``
>  ``'thing': 'sleep'}``
> ``___``
> ``Q: what city did the flintstones live in ?``

> ``Intent: place``
> ``{'Question': 'what city did the flintstones live in',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'the flintstones live in'}``
> ``___``
> ``Q: who invented make-up ?``

> ``Intent: assign_entity``
> ``{'Question': 'who invented make-up',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'invented make-up'}``
> ``___``
> ``Q: is this downdraft ventilation ?``

> ``Intent: confirm``
> ``{'Question': 'is this downdraft ventilation',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'downdraft ventilation'}``
> ``___``
> ``Q: what county is chicago in ?``

> ``Intent: select_option``
> ``{'Question': 'what county is chicago in',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'county',``
>  ``'property': 'chicago in'}``
> ``___``
> ``Q: what type of bridge is the golden gate bridge ?``

> ``Intent: select_option``
> ``{'Question': 'what type of bridge is the golden gate bridge',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'type of bridge',``
>  ``'property': 'the golden gate bridge'}``
> ``___``
> ``Q: what 's the most powerful card in euchre ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': "what's the most powerful card in euchre",``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'euchre',``
>  ``'thing': 's the most powerful card'}``
> ``___``
> ``Q: do you sell an extension kit available for 10' ceilings ?``

> ``Intent: query_action``
> ``{'Question': "do you sell an extension kit available for 10' ceilings",``
>  ``'QuestionIntent': 'query_action',``
>  ``'action': "sell an extension kit available for 10' ceilings"}``
> ``___``
> ``Q: have you finished booting?``

> ``Intent: query_past_action``
> ``{'Question': 'have you finished booting',``
>  ``'QuestionIntent': 'query_past_action',``
>  ``'action': 'finished booting'}``
> ``___``
> ``Q: what tv game show once saw a contestant admit to picking his toes in the shower ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what tv game show once saw a contestant admit to picking his '``
>              ``'toes in the shower',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'the shower',``
>  ``'thing': 'tv game show once saw a contestant admit to picking his toes'}``
> ``___``
> ``Q: what historical event happened in dogtown in 1899 ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what historical event happened in dogtown in 1899',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'dogtown in 1899',``
>  ``'thing': 'historical event happened'}``
> ``___``
> ``Q: who invented the vacuum cleaner ?``

> ``Intent: assign_entity``
> ``{'Question': 'who invented the vacuum cleaner',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'invented the vacuum cleaner'}``
> ``___``
> ``Q: what is november 's birthstone ?``

> ``Intent: retrieve_information``
> ``{'Question': "what is november's birthstone",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': "november's birthstone"}``
> ``___``
> ``Q: who wrote the bible ?``

> ``Intent: assign_entity``
> ``{'Question': 'who wrote the bible',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'wrote the bible'}``
> ``___``
> ``Q: what color of dry wine should be served with veal roasts and chops ?``

> ``Intent: relate_attributes``
> ``{'Question': 'what color of dry wine should be served with veal roasts and '``
>              ``'chops',``
>  ``'QuestionIntent': 'relate_attributes',``
>  ``'property': 'dry wine should be served with veal roasts and chops',``
>  ``'thing': 'color'}``
> ``___``
> ``Q: who shoplifts ?``

> ``Intent: assign_entity``
> ``{'Question': 'who shoplifts',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'shoplifts'}``
> ``___``
> ``Q: has anyone used this on a brick driveway ?``

> ``Intent: assign_entity``
> ``{'Question': 'has anyone used this on a brick driveway',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'used this on a brick driveway'}``
> ``___``
> ``Q: what city gained renown for its pea-soup fogs ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what city gained renown for its pea-soup fogs',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'city gained renown',``
>  ``'thing': 'its pea-soup fogs'}``
> ``___``
> ``Q: what are the names of the tourist attractions in reims ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what are the names of the tourist attractions in reims',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the names',``
>  ``'thing': 'the tourist attractions in reims'}``
> ``___``
> ``Q: what game do steve mcqueen and edward g. robinson play in the cincinnati kid ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what game do steve mcqueen and edward g. robinson play in the '``
>              ``'cincinnati kid',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'play in the cincinnati kid',``
>  ``'thing': 'game do steve mcqueen and edward g. robins'}``
> ``___``
> ``Q: why do some clothing labels say `` use a nonchlorine bleach '' ?``

> ``Intent: explanation``
> ``{'Question': "why do some clothing labels say  use a nonchlorine bleach''",``
>  ``'QuestionIntent': 'explanation',``
>  ``'statement': 'some clothing labels say  use a nonchlorine bleach'}``
> ``___``
> ``Q: do i need to tear off the black outside before i put the new filter into the machine ?``

> ``Intent: confirm``
> ``{'Question': 'do i need to tear off the black outside before i put the new '``
>              ``'filter into the machine',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'need to tear off the black outside before i put the new filter '``
>               ``'into the machine'}``
> ``___``
> ``Q: what does a topophobic actor suffer from ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what does a topophobic actor suffer from',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'a topophobic actor suffer from'}``
> ``___``
> ``Q: which mosquito 's bite draws blood , dt nn cc dt nn . ?``

> ``Intent: select_option``
> ``{'Question': "which mosquito's bite draws blood  dt nn cc dt nn .",``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': "mosquito's bite draws blood  dt nn cc dt nn"}``
> ``___``
> ``Q: what does the name `` justin '' mean ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': "what does the name  justin'' mean",``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'mean',``
>  ``'thing': 'does the name  just'}``
> ``___``
> ``Q: where do people mountain climb in nepal ?``

> ``Intent: place``
> ``{'Question': 'where do people mountain climb in nepal',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'people mountain climb in nepal'}``
> ``___``
> ``Q: where do you store your data?``

> ``Intent: place``
> ``{'Question': 'where do you store your data',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'you store your data'}``
> ``___``
> ``Q: does this come with power cord and dishwasher hook up ?``

> ``Intent: confirm``
> ``{'Question': 'does this come with power cord and dishwasher hook up',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'come with power cord and dishwasher hook up'}``
> ``___``
> ``Q: what country is the world 's largest importer of cognac ?``

> ``Intent: place``
> ``{'Question': "what country is the world's largest importer of cognac",``
>  ``'QuestionIntent': 'place',``
>  ``'thing': "the world's largest importer of cognac"}``
> ``___``
> ``Q: what was the number of people that randy steven craft was convicted of killing ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what was the number of people that randy steven craft was '``
>              ``'convicted of killing',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the number',``
>  ``'thing': 'people that randy steven craft was convicted of killing'}``
> ``___``
> ``Q: who is behind the name of the harvey wallbanger drink ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is behind the name of the harvey wallbanger drink',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is behind the name',``
>  ``'thing': 'the harvey wallbanger drink'}``
> ``___``
> ``Q: who was the star of the 1965 broadway hit golden boy ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the star of the 1965 broadway hit golden boy',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the star',``
>  ``'thing': 'the 1965 broadway hit golden boy'}``
> ``___``
> ``Q: why were people recruited for the vietnam war ?``

> ``Intent: explanation``
> ``{'Question': 'why were people recruited for the vietnam war',``
>  ``'QuestionIntent': 'explanation',``
>  ``'statement': 'people recruited for the vietnam war'}``
> ``___``
> ``Q: where must a soccer goalie stand to be permitted to handle the ball ?``

> ``Intent: place``
> ``{'Question': 'where must a soccer goalie stand to be permitted to handle the '``
>              ``'ball',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'must a soccer goalie stand to be permitted to handle the ball'}``
> ``___``
> ``Q: what is the city in which maurizio pellegrin lives called ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what is the city in which maurizio pellegrin lives called',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'which maurizio pellegrin lives called',``
>  ``'thing': 'is the city'}``
> ``___``
> ``Q: who is malaysia 's 43rd prime minister ?``

> ``Intent: assign_entity``
> ``{'Question': "who is malaysia's 43rd prime minister",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': "is malaysia's 43rd prime minister"}``
> ``___``
> ``Q: how do you match a name to a social security number ?``

> ``Intent: step_by_step``
> ``{'Question': 'how do you match a name to a social security number',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'you match name social security number'}``
> ``___``
> ``Q: who was the first woman to fly solo across the atlantic ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the first woman to fly solo across the atlantic',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the first woman',``
>  ``'thing': 'fly solo across the atlantic'}``
> ``___``
> ``Q: who held the endurance record for women pilots in 1929 ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who held the endurance record for women pilots in 1929',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'held the endurance record',``
>  ``'thing': 'women pilots in 1929'}``
> ``___``
> ``Q: what are equity securities ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what are equity securities',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'equity securities'}``
> ``___``
> ``Q: is there a cab available for airport?``

> ``Intent: confirm``
> ``{'Question': 'is there a cab available for airport',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'a cab available for airport'}``
> ``___``
> ``Q: what was the occupation of mandy rice-davies ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what was the occupation of mandy rice-davies',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the occupation',``
>  ``'thing': 'mandy rice-davies'}``
> ``___``
> ``Q: what two colors are you blind to if you suffer from protanopia ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what two colors are you blind to if you suffer from protanopia',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'protanopia',``
>  ``'thing': 'two colors are you blind to if you suffer'}``
> ``___``
> ``Q: what city is sometimes called gotham ?``

> ``Intent: place``
> ``{'Question': 'what city is sometimes called gotham',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'sometimes called gotham'}``
> ``___``
> ``Q: who 's the founder and editor of the national review ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who's the founder and editor of the national review",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 's the founder and editor',``
>  ``'thing': 'the national review'}``
> ``___``
> ``Q: what is the function of ram ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the function of ram',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the function',``
>  ``'thing': 'ram'}``
> ``___``
> ``Q: who is the best known villain of the 165 gunpowder plot ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is the best known villain of the 165 gunpowder plot',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is the best known villa',``
>  ``'thing': 'of the 165 gunpowder plot'}``
> ``___``
> ``Q: will this work on my astro turf sun deck for picking up bugs and leaves ?``

> ``Intent: confirm``
> ``{'Question': 'will this work on my astro turf sun deck for picking up bugs and '``
>              ``'leaves',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'work on my astro turf sun deck for picking up bugs and leaves'}``
> ``___``
> ``Q: what is bph ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is bph',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'bph'}``
> ``___``
> ``Q: what is the real name of disc jockey `` wolfman jack '' ?``

> ``Intent: describe_attribute``
> ``{'Question': "what is the real name of disc jockey  wolfman jack''",``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the real name',``
>  ``'thing': 'disc jockey  wolfman jack'}``
> ``___``
> ``Q: what city is served by logan international airport ?``

> ``Intent: place``
> ``{'Question': 'what city is served by logan international airport',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'served by logan international airport'}``
> ``___``
> ``Q: where is the danube ?``

> ``Intent: place``
> ``{'Question': 'where is the danube',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'the danube'}``
> ``___``
> ``Q: who wrote the poem that starts `` i love your lips when they 're wet with wine and red with a warm desire '' ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who wrote the poem that starts  i love your lips when they're "``
>              ``"wet with wine and red with a warm desire''",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': "wrote the poem that starts  i love your lips when they're wet",``
>  ``'thing': 'wine and red with a warm desire'}``
> ``___``
> ``Q: why was the l.a. office of shea and gould closed ?``

> ``Intent: explanation``
> ``{'Question': 'why was the l.a. office of shea and gould closed',``
>  ``'QuestionIntent': 'explanation',``
>  ``'statement': 'the l.a. office of shea and gould closed'}``
> ``___``
> ``Q: what astronomical phenomenon takes place in jan. 1999 ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what astronomical phenomenon takes place in jan. 1999',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'takes place in jan. 1999',``
>  ``'thing': 'astronomical phenomen'}``
> ``___``
> ``Q: who coined the term nn cyberspace `` in his novel nn neuromancer '' ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who coined the term nn cyberspace  in his novel nn neuromancer''",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'coined the term nn cyberspace',``
>  ``'thing': 'his novel nn neuromancer'}``
> ``___``
> ``Q: who created the comic strip , `` garfield '' ?``

> ``Intent: assign_entity``
> ``{'Question': "who created the comic strip   garfield''",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'created the comic strip   garfield'}``
> ``___``
> ``Q: what is the history of valentine 's day cards ?``

> ``Intent: describe_attribute``
> ``{'Question': "what is the history of valentine's day cards",``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the history',``
>  ``'thing': "valentine's day cards"}``
> ``___``
> ``Q: who was whitcomb judson ?``

> ``Intent: assign_entity``
> ``{'Question': 'who was whitcomb judson',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'was whitcomb judson'}``
> ``___``
> ``Q: will it work with gfe29hmdaes?``

> ``Intent: confirm``
> ``{'Question': 'will it work with gfe29hmdaes',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'work with gfe29hmdaes'}``
> ``___``
> ``Q: what does nafta stand for ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what does nafta stand for',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'nafta stand for'}``
> ``___``
> ``Q: what country contains africa 's northernmost point ?``

> ``Intent: place``
> ``{'Question': "what country contains africa's northernmost point",``
>  ``'QuestionIntent': 'place',``
>  ``'thing': "contains africa's northernmost point"}``
> ``___``
> ``Q: when did cnn begin broadcasting ?``

> ``Intent: time``
> ``{'Question': 'when did cnn begin broadcasting',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'cnn begin broadcasting'}``
> ``___``
> ``Q: who received the will rogers award in 1989 ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who received the will rogers award in 1989',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'received the will rogers award',``
>  ``'thing': '1989'}``
> ``___``
> ``Q: what country 's national passenger rail system is called via ?``

> ``Intent: place``
> ``{'Question': "what country's national passenger rail system is called via",``
>  ``'QuestionIntent': 'place',``
>  ``'property': 'called via',``
>  ``'thing': 's national passenger rail system'}``
> ``___``
> ``Q: what actor said in a day at the races : `` either he 's dead or my watch has stopped '' ?``

> ``Intent: select_option``
> ``{'Question': "what actor said in a day at the races :  either he's dead or my "``
>              ``"watch has stopped''",``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': "actor said in a day at the races :  either he's dead or my watch",``
>  ``'property': 'stopped'}``
> ``___``
> ``Q: when will the millennium officially begin ?``

> ``Intent: time``
> ``{'Question': 'when will the millennium officially begin',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the millennium officially begin'}``
> ``___``
> ``Q: who killed kurt cobain ?``

> ``Intent: assign_entity``
> ``{'Question': 'who killed kurt cobain',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'killed kurt cobain'}``
> ``___``
> ``Q: what european city do nicois live in ?``

> ``Intent: select_option``
> ``{'Question': 'what european city do nicois live in',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'european city do nico',``
>  ``'property': 'live in'}``
> ``___``
> ``Q: who invented the paper clip ?``

> ``Intent: assign_entity``
> ``{'Question': 'who invented the paper clip',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'invented the paper clip'}``
> ``___``
> ``Q: who was the first russian astronaut to walk in space ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the first russian astronaut to walk in space',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the first russian astronaut',``
>  ``'thing': 'walk in space'}``
> ``___``
> ``Q: who is stephen hawking ?``

> ``Intent: assign_entity``
> ``{'Question': 'who is stephen hawking',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'is stephen hawking'}``
> ``___``
> ``Q: who was william henry harrison ?``

> ``Intent: assign_entity``
> ``{'Question': 'who was william henry harrison',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'was william henry harrison'}``
> ``___``
> ``Q: what was the bridge of san luis rey made of ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what was the bridge of san luis rey made of',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the bridge',``
>  ``'thing': 'san luis rey made of'}``
> ``___``
> ``Q: how much would a black-and-white 1-cent stamp be worth , thomas jefferson on it , ?``

> ``Intent: quantity``
> ``{'Question': 'how much would a black-and-white 1-cent stamp be worth  thomas '``
>              ``'jefferson on it',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'would a black-and-white 1-cent stamp be worth  thomas jefferson on '``
>           ``'it'}``
> ``___``
> ``Q: is the cooking grate removable ?``

> ``Intent: confirm``
> ``{'Question': 'is the cooking grate removable',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'cooking grate removable'}``
> ``___``
> ``Q: who was president of costa rica in 1994 ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was president of costa rica in 1994',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was president',``
>  ``'thing': 'costa rica in 1994'}``
> ``___``
> ``Q: what is the current ticket fare from from cairo to barbados ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what is the current ticket fare from from cairo to barbados',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'from cairo to barbados',``
>  ``'thing': 'is the current ticket fare'}``
> ``___``
> ``Q: how many miles is it to ohio from north carolina ?``

> ``Intent: quantity``
> ``{'Question': 'how many miles is it to ohio from north carolina',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'miles is it to ohio from north carolina'}``
> ``___``
> ``Q: what are other ways of getting stretch marks besides pregnancy , weight loss , and weight lifting ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what are other ways of getting stretch marks besides pregnancy  '``
>              ``'weight loss  and weight lifting',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'other ways',``
>  ``'thing': 'getting stretch marks besides pregnancy  weight loss  and weight '``
>           ``'lifting'}``
> ``___``
> ``Q: what does the name `` anthony '' mean ?``

> ``Intent: retrieve_information``
> ``{'Question': "what does the name  anthony'' mean",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': "the name  anthony'' mean"}``
> ``___``
> ``Q: what do mormons believe ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what do mormons believe',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'mormons believe'}``
> ``___``
> ``Q: is there a truck parked infront of the house ?``

> ``Intent: confirm``
> ``{'Question': 'is there a truck parked infront of the house',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'a truck parked infront of the house'}``
> ``___``
> ``Q: who is reputed to be the greatest maker of violins ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is reputed to be the greatest maker of violins',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is reputed',``
>  ``'thing': 'be the greatest maker of violins'}``
> ``___``
> ``Q: when not adventuring on rann , what does adam strange call his profession ?``

> ``Intent: relate_time_and_thing``
> ``{'Question': 'when not adventuring on rann  what does adam strange call his '``
>              ``'profession',``
>  ``'QuestionIntent': 'relate_time_and_thing',``
>  ``'thing': 'does adam strange call his profession',``
>  ``'time': 'not adventuring on rann'}``
> ``___``
> ``Q: who famously rode to warn the people of massachusetts that the british were coming ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who famously rode to warn the people of massachusetts that the '``
>              ``'british were coming',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'famously rode',``
>  ``'thing': 'warn the people of massachusetts that the british were coming'}``
> ``___``
> ``Q: who was the columbia pictures head who forged actor cliff robertson 's name on a  , 000 check ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the columbia pictures head who forged actor cliff '``
>              ``"robertson's name on a   000 check",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the columbia pictures head',``
>  ``'thing': "forged actor cliff robertson's name on a   000 check"}``
> ``___``
> ``Q: what company 's logo is a `` w '' in a circle ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': "what company's logo is a  w'' in a circle",``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'a circle',``
>  ``'thing': "company's logo is a  w"}``
> ``___``
> ``Q: who are woody woodpecker 's niece and nephew ?``

> ``Intent: assign_entity``
> ``{'Question': "who are woody woodpecker's niece and nephew",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': "are woody woodpecker's niece and nephew"}``
> ``___``
> ``Q: who claimed to be the world 's most perfectly-developed man ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who claimed to be the world's most perfectly-developed man",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'claimed',``
>  ``'thing': "be the world's most perfectly-developed man"}``
> ``___``
> ``Q: who 's played the most games for the new york yankees ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who's played the most games for the new york yankees",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 's played the most games',``
>  ``'thing': 'the new york yankees'}``
> ``___``
> ``Q: who was the star of leave it to beaver ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the star of leave it to beaver',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the star',``
>  ``'thing': 'leave it to beaver'}``
> ``___``
> ``Q: what ocean is the largest in the world ?``

> ``Intent: select_option``
> ``{'Question': 'what ocean is the largest in the world',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'ocean',``
>  ``'property': 'the largest in the world'}``
> ``___``
> ``Q: what 's the closest g2 spectrum yellow dwarf to earth ?``

> ``Intent: retrieve_information``
> ``{'Question': "what's the closest g2 spectrum yellow dwarf to earth",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 's the closest g2 spectrum yellow dwarf to earth'}``
> ``___``
> ``Q: how was the element calcium named ?``

> ``Intent: explanation``
> ``{'Question': 'how was the element calcium named',``
>  ``'QuestionIntent': 'explanation',``
>  ``'statement': 'the element calcium named'}``
> ``___``
> ``Q: who was the first black golfer to tee off in the masters ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the first black golfer to tee off in the masters',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the first black golfer',``
>  ``'thing': 'tee off in the masters'}``
> ``___``
> ``Q: what 's the nickname of oddsmaker jimmy snyder ?``

> ``Intent: relate_attributes``
> ``{'Question': "what's the nickname of oddsmaker jimmy snyder",``
>  ``'QuestionIntent': 'relate_attributes',``
>  ``'property': 'oddsmaker jimmy snyder',``
>  ``'thing': 's the nickname'}``
> ``___``
> ``Q: what las vegas hotel burned in november , 1980 , with the loss of 84 lives ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what las vegas hotel burned in november  1980  with the loss of '``
>              ``'84 lives',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'november  1980  with the loss of 84 lives',``
>  ``'thing': 'las vegas hotel burned'}``
> ``___``
> ``Q: when is boxing day ?``

> ``Intent: time``
> ``{'Question': 'when is boxing day',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'boxing day'}``
> ``___``
> ``Q: where can i find correct tabs for third eye blind songs ?``

> ``Intent: place``
> ``{'Question': 'where can i find correct tabs for third eye blind songs',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'can i find correct tabs for third eye blind songs'}``
> ``___``
> ``Q: what is a living being?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is a living being',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'a living being'}``
> ``___``
> ``Q: what is the mascot for notre dame university ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the mascot for notre dame university',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'is the mascot',``
>  ``'thing': 'notre dame university'}``
> ``___``
> ``Q: who was the first holy roman emperor ?``

> ``Intent: assign_entity``
> ``{'Question': 'who was the first holy roman emperor',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'was the first holy roman emperor'}``
> ``___``
> ``Q: whose husbands have included conrad hilton jr. , and michael wilding ?``

> ``Intent: responsible_entity``
> ``{'Question': 'whose husbands have included conrad hilton jr.  and michael '``
>              ``'wilding',``
>  ``'QuestionIntent': 'responsible_entity',``
>  ``'thing': 'husbands have included conrad hilton jr.  and michael wilding'}``
> ``___``
> ``Q: who was the only u.s. president to wear a nazi uniform ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the only u.s. president to wear a nazi uniform',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the only u.s. president',``
>  ``'thing': 'wear a nazi uniform'}``
> ``___``
> ``Q: what makes popcorn pop ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what makes popcorn pop',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'makes popcorn pop'}``
> ``___``
> ``Q: how far do you have to run if you hit a home run ?``

> ``Intent: distance``
> ``{'Question': 'how far do you have to run if you hit a home run',``
>  ``'QuestionIntent': 'distance',``
>  ``'location': 'do you have to run if you hit a home run'}``
> ``___``
> ``Q: what is answers.com 's address ?``

> ``Intent: retrieve_information``
> ``{'Question': "what is answers.com's address",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': "answers.com's address"}``
> ``___``
> ``Q: who was the pride of the yankees ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the pride of the yankees',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the pride',``
>  ``'thing': 'the yankees'}``
> ``___``
> ``Q: who started the dominos pizza chain ?``

> ``Intent: assign_entity``
> ``{'Question': 'who started the dominos pizza chain',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'started the dominos pizza chain'}``
> ``___``
> ``Q: what sea did the romans call mare nostrum ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what sea did the romans call mare nostrum',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'sea',``
>  ``'thing': 'the romans call mare nostrum'}``
> ``___``
> ``Q: what sports event is meyer wolfsheim supposed to have fixed in the great gatsby ?``

> ``Intent: select_option``
> ``{'Question': 'what sports event is meyer wolfsheim supposed to have fixed in '``
>              ``'the great gatsby',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'sports event',``
>  ``'property': 'meyer wolfsheim supposed to have fixed in the great gatsby'}``
> ``___``
> ``Q: who lives at 39 stone canyon way ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who lives at 39 stone canyon way',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'lives at 39 stone cany',``
>  ``'thing': 'way'}``
> ``___``
> ``Q: what longtime game show host dropped dead while jogging in central park in 1984 ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what longtime game show host dropped dead while jogging in '``
>              ``'central park in 1984',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'central park in 1984',``
>  ``'thing': 'longtime game show host dropped dead while jogging'}``
> ``___``
> ``Q: what animal has the biggest eyes ?``

> ``Intent: select_option``
> ``{'Question': 'what animal has the biggest eyes',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'animal',``
>  ``'property': 'the biggest eyes'}``
> ``___``
> ``Q: who directed citizen kane ?``

> ``Intent: assign_entity``
> ``{'Question': 'who directed citizen kane',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'directed citizen kane'}``
> ``___``
> ``Q: who made the first airplane ?``

> ``Intent: assign_entity``
> ``{'Question': 'who made the first airplane',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'made the first airplane'}``
> ``___``
> ``Q: what fictional character is known as the `` melancholy dane '' ?``

> ``Intent: select_option``
> ``{'Question': "what fictional character is known as the  melancholy dane''",``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'fictional character',``
>  ``'property': 'known as the  melancholy dane'}``
> ``___``
> ``Q: what day was pearl harbor attacked in 1942 ?``

> ``Intent: time``
> ``{'Question': 'what day was pearl harbor attacked in 1942',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'pearl harbor attacked in 1942'}``
> ``___``
> ``Q: what is the average cost for four years of medical school ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the average cost for four years of medical school',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the average cost for four years',``
>  ``'thing': 'medical school'}``
> ``___``
> ``Q: do you ship item to pr?``

> ``Intent: query_action``
> ``{'Question': 'do you ship item to pr',``
>  ``'QuestionIntent': 'query_action',``
>  ``'action': 'ship item to pr'}``
> ``___``
> ``Q: who established a viking colony in greenland about 985 ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who established a viking colony in greenland about 985',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'established a viking colony',``
>  ``'thing': 'greenland about 985'}``
> ``___``
> ``Q: how many villi are found in the small intestine ?``

> ``Intent: quantity``
> ``{'Question': 'how many villi are found in the small intestine',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'villi are found in the small intestine'}``
> ``___``
> ``Q: what is d.b. cooper known for ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is d.b. cooper known for',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'd.b. cooper known for'}``
> ``___``
> ``Q: when did fraze get his first patent for the pull-tab can ?``

> ``Intent: time``
> ``{'Question': 'when did fraze get his first patent for the pull-tab can',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'fraze get his first patent for the pull-tab can'}``
> ``___``
> ``Q: how long is the coney island boardwalk ?``

> ``Intent: duration``
> ``{'Question': 'how long is the coney island boardwalk',``
>  ``'QuestionIntent': 'duration',``
>  ``'statement': 'is the coney island boardwalk'}``
> ``___``
> ``Q: who won the nobel peace prize in 1991 ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who won the nobel peace prize in 1991',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'w',``
>  ``'thing': 'the nobel peace prize in 1991'}``
> ``___``
> ``Q: who was the first person to study the stars ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the first person to study the stars',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the first pers',``
>  ``'thing': 'to study the stars'}``
> ``___``
> ``Q: how can i find a phone number of someone if i only know their email address ?``

> ``Intent: step_by_step``
> ``{'Question': 'how can i find a phone number of someone if i only know their '``
>              ``'email address',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'find phone number someone if only know their email address'}``
> ``___``
> ``Q: who was red grange ?``

> ``Intent: assign_entity``
> ``{'Question': 'who was red grange',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'was red grange'}``
> ``___``
> ``Q: who was the democratic nominee in the american presidential election ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the democratic nominee in the american presidential '``
>              ``'election',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the democratic nominee',``
>  ``'thing': 'the american presidential election'}``
> ``___``
> ``Q: what is a fear of passing high objects ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is a fear of passing high objects',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'a fear',``
>  ``'thing': 'passing high objects'}``
> ``___``
> ``Q: how many colonies were involved in the american revolution ?``

> ``Intent: quantity``
> ``{'Question': 'how many colonies were involved in the american revolution',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'colonies were involved in the american revolution'}``
> ``___``
> ``Q: who is the prophet that is most connected to the dead sea ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is the prophet that is most connected to the dead sea',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is the prophet that is most connected',``
>  ``'thing': 'the dead sea'}``
> ``___``
> ``Q: is there any pizza left ?``

> ``Intent: confirm``
> ``{'Question': 'is there any pizza left',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'any pizza left'}``
> ``___``
> ``Q: who sells viagra ?``

> ``Intent: assign_entity``
> ``{'Question': 'who sells viagra',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'sells viagra'}``
> ``___``
> ``Q: how can i find out what year a beanie baby was introduced ?``

> ``Intent: step_by_step``
> ``{'Question': 'how can i find out what year a beanie baby was introduced',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'find out year beanie baby is introduced'}``
> ``___``
> ``Q: why did several san diego schools stop serving apples to students ?``

> ``Intent: explanation``
> ``{'Question': 'why did several san diego schools stop serving apples to '``
>              ``'students',``
>  ``'QuestionIntent': 'explanation',``
>  ``'statement': 'several san diego schools stop serving apples to students'}``
> ``___``
> ``Q: what is ethology ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is ethology',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'ethology'}``
> ``___``
> ``Q: what was american folk hero john chapman 's nickname ?``

> ``Intent: retrieve_information``
> ``{'Question': "what was american folk hero john chapman's nickname",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': "american folk hero john chapman's nickname"}``
> ``___``
> ``Q: who was the first president to appoint a woman to head a cabinet ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the first president to appoint a woman to head a cabinet',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the first president',``
>  ``'thing': 'appoint a woman to head a cabinet'}``
> ``___``
> ``Q: what does a nihilist believe in ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what does a nihilist believe in',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'a nihilist believe in'}``
> ``___``
> ``Q: how much money are dumbo 's ears insured for ?``

> ``Intent: quantity``
> ``{'Question': "how much money are dumbo's ears insured for",``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': "money are dumbo's ears insured for"}``
> ``___``
> ``Q: what 19th-century writer had a country estate on the hudson dubbed sunnyside ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what 19th-century writer had a country estate on the hudson '``
>              ``'dubbed sunnyside',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'the hudson dubbed sunnyside',``
>  ``'thing': '19th-century writer had a country estate'}``
> ``___``
> ``Q: where is procter & gamble based in the u.s. ?``

> ``Intent: place``
> ``{'Question': 'where is procter & gamble based in the u.s.',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'procter & gamble based in the u.s'}``
> ``___``
> ``Q: what is the only gland in humans that can regenerate itself ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what is the only gland in humans that can regenerate itself',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'humans that can regenerate itself',``
>  ``'thing': 'is the only gland'}``
> ``___``
> ``Q: what actor came to dinner in guess who 's coming to dinner ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': "what actor came to dinner in guess who's coming to dinner",``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': "guess who's coming to dinner",``
>  ``'thing': 'actor came to dinner'}``
> ``___``
> ``Q: who invented the radio ?``

> ``Intent: assign_entity``
> ``{'Question': 'who invented the radio',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'invented the radio'}``
> ``___``
> ``Q: when did the jurassic period end ?``

> ``Intent: time``
> ``{'Question': 'when did the jurassic period end',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the jurassic period end'}``
> ``___``
> ``Q: what disease is transmitted by the anopheles mosquito ?``

> ``Intent: select_option``
> ``{'Question': 'what disease is transmitted by the anopheles mosquito',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'disease',``
>  ``'property': 'transmitted by the anopheles mosquito'}``
> ``___``
> ``Q: what is australia day ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is australia day',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'australia day'}``
> ``___``
> ``Q: what is a rhomboideus minor ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is a rhomboideus minor',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'a rhomboideus minor'}``
> ``___``
> ``Q: who served as inspiration for the schoolteacher portrayed by robin williams in `` dead poets society '' ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who served as inspiration for the schoolteacher portrayed by '``
>              ``"robin williams in  dead poets society''",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'served as inspirati',``
>  ``'thing': 'for the schoolteacher portrayed by robin williams in  dead poets '``
>           ``'society'}``
> ``___``
> ``Q: who was monet ?``

> ``Intent: assign_entity``
> ``{'Question': 'who was monet',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'was monet'}``
> ``___``
> ``Q: are the lights dimmable?``

> ``Intent: confirm``
> ``{'Question': 'are the lights dimmable',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'lights dimmable'}``
> ``___``
> ``Q: how many cds has garth brooks sold ?``

> ``Intent: quantity``
> ``{'Question': 'how many cds has garth brooks sold',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'cds has garth brooks sold'}``
> ``___``
> ``Q: who wrote the red badge of courage ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who wrote the red badge of courage',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'wrote the red badge',``
>  ``'thing': 'courage'}``
> ``___``
> ``Q: who is the composer of `` canon in d major '' ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who is the composer of  canon in d major''",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is the composer',``
>  ``'thing': 'canon in d major'}``
> ``___``
> ``Q: do these work on induction cooktops ?``

> ``Intent: confirm``
> ``{'Question': 'do these work on induction cooktops',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'work on induction cooktops'}``
> ``___``
> ``Q: which ventura county police department seized the largest cocaine shipment in it 's history ?``

> ``Intent: select_option``
> ``{'Question': 'which ventura county police department seized the largest '``
>              ``"cocaine shipment in it's history",``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'ventura county police department seized the largest cocaine '``
>            ``"shipment in it's history"}``
> ``___``
> ``Q: in what year did ireland elect its first woman president ?``

> ``Intent: time``
> ``{'Question': 'in what year did ireland elect its first woman president',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'ireland elect its first woman president'}``
> ``___``
> ``Q: where 's the petrified forest ?``

> ``Intent: place``
> ``{'Question': "where's the petrified forest",``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'the petrified forest'}``
> ``___``
> ``Q: what vladimir nabokov novel features professor humbert in love with a 12-year-old girl ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what vladimir nabokov novel features professor humbert in love '``
>              ``'with a 12-year-old girl',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'love with a 12-year-old girl',``
>  ``'thing': 'vladimir nabokov novel features professor humbert'}``
> ``___``
> ``Q: who killed caesar ?``

> ``Intent: assign_entity``
> ``{'Question': 'who killed caesar',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'killed caesar'}``
> ``___``
> ``Q: who starred in singing in the rain and the singing nun ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who starred in singing in the rain and the singing nun',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'starred',``
>  ``'thing': 'singing in the rain and the singing nun'}``
> ``___``
> ``Q: is this appliance quiet enough to keep in the house as a spare?``

> ``Intent: confirm``
> ``{'Question': 'is this appliance quiet enough to keep in the house as a spare',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'appliance quiet enough to keep in the house as a spare'}``
> ``___``
> ``Q: who is the leading competitor of trans union company ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is the leading competitor of trans union company',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is the leading competitor',``
>  ``'thing': 'trans union company'}``
> ``___``
> ``Q: do these cooktops require 220 outlet ?``

> ``Intent: confirm``
> ``{'Question': 'do these cooktops require 220 outlet',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'cooktops require 220 outlet'}``
> ``___``
> ``Q: what are cushman and wakefield known for ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what are cushman and wakefield known for',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'cushman and wakefield known for'}``
> ``___``
> ``Q: what can i use to remove the stubborn gummed labels from some diskettes ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what can i use to remove the stubborn gummed labels from some '``
>              ``'diskettes',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'some diskettes',``
>  ``'thing': 'can i use to remove the stubborn gummed labels'}``
> ``___``
> ``Q: what texas city got its name from the spanish for `` yellow '' ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': "what texas city got its name from the spanish for  yellow''",``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'the spanish for  yellow',``
>  ``'thing': 'texas city got its name'}``
> ``___``
> ``Q: what was the name of the orca that died of a fungal infection ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what was the name of the orca that died of a fungal infection',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the name',``
>  ``'thing': 'the orca that died of a fungal infection'}``
> ``___``
> ``Q: what european country is home to the beer-producing city of budweis ?``

> ``Intent: select_option``
> ``{'Question': 'what european country is home to the beer-producing city of '``
>              ``'budweis',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'european country',``
>  ``'property': 'home to the beer-producing city of budweis'}``
> ``___``
> ``Q: when did hitler come to power in germany ?``

> ``Intent: time``
> ``{'Question': 'when did hitler come to power in germany',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'hitler come to power in germany'}``
> ``___``
> ``Q: who sought to create the great society ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who sought to create the great society',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'sought',``
>  ``'thing': 'create the great society'}``
> ``___``
> ``Q: what is the best college in the country ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what is the best college in the country',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'the country',``
>  ``'thing': 'is the best college'}``
> ``___``
> ``Q: what are amphibians ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what are amphibians',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'amphibians'}``
> ``___``
> ``Q: what 's the slowest olympic swimming stroke ?``

> ``Intent: retrieve_information``
> ``{'Question': "what's the slowest olympic swimming stroke",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 's the slowest olympic swimming stroke'}``
> ``___``
> ``Q: where is windsor castle ?``

> ``Intent: place``
> ``{'Question': 'where is windsor castle',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'windsor castle'}``
> ``___``
> ``Q: what does an average daycare provider get paid in new england ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what does an average daycare provider get paid in new england',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'an average daycare provider get paid in new england'}``
> ``___``
> ``Q: who is the incredible hulk in reality ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is the incredible hulk in reality',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is the incredible hulk',``
>  ``'thing': 'reality'}``
> ``___``
> ``Q: who was the first american citizen awarded the albert medal of the society of arts ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the first american citizen awarded the albert medal of '``
>              ``'the society of arts',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the first american citizen awarded the albert medal',``
>  ``'thing': 'the society of arts'}``
> ``___``
> ``Q: what does it mean `` rupee depreciates '' ?``

> ``Intent: retrieve_information``
> ``{'Question': "what does it mean  rupee depreciates''",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'it mean  rupee depreciates'}``
> ``___``
> ``Q: who was the first woman governor of wyoming ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the first woman governor of wyoming',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the first woman governor',``
>  ``'thing': 'wyoming'}``
> ``___``
> ``Q: what two south american countries do n't border brazil ?``

> ``Intent: retrieve_information``
> ``{'Question': "what two south american countries do n't border brazil",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': "two south american countries do n't border brazil"}``
> ``___``
> ``Q: what is molybdenum ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is molybdenum',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'molybdenum'}``
> ``___``
> ``Q: who 's the only man to have won the olympic decathlon twice ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who's the only man to have won the olympic decathlon twice",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 's the only man',``
>  ``'thing': 'have won the olympic decathlon twice'}``
> ``___``
> ``Q: who was the first jockey to ride two triple crown winners ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the first jockey to ride two triple crown winners',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the first jockey',``
>  ``'thing': 'ride two triple crown winners'}``
> ``___``
> ``Q: what j.r.r. tolkien book features bilbo baggins as the central character ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what j.r.r. tolkien book features bilbo baggins as the central '``
>              ``'character',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'j.r.r. tolkien book features bilbo baggins',``
>  ``'thing': 'the central character'}``
> ``___``
> ``Q: who invented the stethoscope ?``

> ``Intent: assign_entity``
> ``{'Question': 'who invented the stethoscope',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'invented the stethoscope'}``
> ``___``
> ``Q: where can i find pictorial directions on how to build a very simple treehouse ?``

> ``Intent: place``
> ``{'Question': 'where can i find pictorial directions on how to build a very '``
>              ``'simple treehouse',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'can i find pictorial directions on how to build a very simple '``
>           ``'treehouse'}``
> ``___``
> ``Q: who runs andy capp 's favorite pub ?``

> ``Intent: assign_entity``
> ``{'Question': "who runs andy capp's favorite pub",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': "runs andy capp's favorite pub"}``
> ``___``
> ``Q: what toy company is the world 's no.1 maker of female apparel ?``

> ``Intent: select_option``
> ``{'Question': "what toy company is the world's no.1 maker of female apparel",``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'toy company',``
>  ``'property': "the world's no.1 maker of female apparel"}``
> ``___``
> ``Q: what is the name of the chronic neurological autoimmune disease which attacks the protein sheath that surrounds nerve cells causing a gradual loss of movement in the body ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the name of the chronic neurological autoimmune disease '``
>              ``'which attacks the protein sheath that surrounds nerve cells '``
>              ``'causing a gradual loss of movement in the body',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the name',``
>  ``'thing': 'the chronic neurological autoimmune disease which attacks the '``
>           ``'protein sheath that surrounds nerve cells causing a gradual loss of '``
>           ``'movement in the body'}``
> ``___``
> ``Q: what is the state nickname of mississippi ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the state nickname of mississippi',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the state nickname',``
>  ``'thing': 'mississippi'}``
> ``___``
> ``Q: is this for electric stoves ?``

> ``Intent: confirm``
> ``{'Question': 'is this for electric stoves',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'for electric stoves'}``
> ``___``
> ``Q: what is gymnophobia ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is gymnophobia',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'gymnophobia'}``
> ``___``
> ``Q: what is artificial intelligence ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is artificial intelligence',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'artificial intelligence'}``
> ``___``
> ``Q: who said `` give me liberty or give me death '' ?``

> ``Intent: assign_entity``
> ``{'Question': "who said  give me liberty or give me death''",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'said  give me liberty or give me death'}``
> ``___``
> ``Q: who was the prophet of the muslim people ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the prophet of the muslim people',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the prophet',``
>  ``'thing': 'the muslim people'}``
> ``___``
> ``Q: what day of the week sees the most fatal car accidents ?``

> ``Intent: relate_attributes``
> ``{'Question': 'what day of the week sees the most fatal car accidents',``
>  ``'QuestionIntent': 'relate_attributes',``
>  ``'property': 'the week sees the most fatal car accidents',``
>  ``'thing': 'day'}``
> ``___``
> ``Q: what war did florence nightingale tend the troops in ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what war did florence nightingale tend the troops in',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'war',``
>  ``'thing': 'florence nightingale tend the troops in'}``
> ``___``
> ``Q: what do bee hives do in cranberry bogs ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what do bee hives do in cranberry bogs',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'cranberry bogs',``
>  ``'thing': 'do bee hives do'}``
> ``___``
> ``Q: whose kidnaping was termed the crime of the century ?``

> ``Intent: responsible_entity``
> ``{'Question': 'whose kidnaping was termed the crime of the century',``
>  ``'QuestionIntent': 'responsible_entity',``
>  ``'thing': 'kidnaping was termed the crime of the century'}``
> ``___``
> ``Q: what album put the beatles on the cover of time in 1967 ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what album put the beatles on the cover of time in 1967',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'the cover of time in 1967',``
>  ``'thing': 'album put the beatles'}``
> ``___``
> ``Q: what are some interesting facts and information about dogsledding ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what are some interesting facts and information about '``
>              ``'dogsledding',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'some interesting facts and information about dogsledding'}``
> ``___``
> ``Q: how many students attend the university of massachusetts ?``

> ``Intent: quantity``
> ``{'Question': 'how many students attend the university of massachusetts',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'students attend the university of massachusetts'}``
> ``___``
> ``Q: what actor married john f. kennedy 's sister ?``

> ``Intent: retrieve_information``
> ``{'Question': "what actor married john f. kennedy's sister",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': "actor married john f. kennedy's sister"}``
> ``___``
> ``Q: who wrote the song , `` stardust '' ?``

> ``Intent: assign_entity``
> ``{'Question': "who wrote the song   stardust''",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'wrote the song   stardust'}``
> ``___``
> ``Q: what is the dialogue circle in cartoons called ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what is the dialogue circle in cartoons called',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'cartoons called',``
>  ``'thing': 'is the dialogue circle'}``
> ``___``
> ``Q: when is the site www.questions.com going to open ?``

> ``Intent: time``
> ``{'Question': 'when is the site www.questions.com going to open',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the site www.questions.com going to open'}``
> ``___``
> ``Q: what is the highest waterfall in the united states ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what is the highest waterfall in the united states',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'the united states',``
>  ``'thing': 'is the highest waterfall'}``
> ``___``
> ``Q: it's written that the dimensions are 7x7x4inches, is it right?``

> ``Intent: confirm``
> ``{'Question': "it's written that the dimensions are 7x7x4inches is it right",``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': "it's written that the dimensions are 7x7x4inches"}``
> ``___``
> ``Q: who were leaders of the byzantine empire ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who were leaders of the byzantine empire',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'were leaders',``
>  ``'thing': 'the byzantine empire'}``
> ``___``
> ``Q: how do ouija boards work ?``

> ``Intent: step_by_step``
> ``{'Question': 'how do ouija boards work',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'ouija boards work'}``
> ``___``
> ``Q: who sang about desmond and molly jones ?``

> ``Intent: assign_entity``
> ``{'Question': 'who sang about desmond and molly jones',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'sang about desmond and molly jones'}``
> ``___``
> ``Q: what does `` extended definition '' mean and how would one write a paper on it ?``

> ``Intent: retrieve_information``
> ``{'Question': "what does  extended definition'' mean and how would one write a "``
>              ``'paper on it',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': "extended definition'' mean and how would one write a paper on it"}``
> ``___``
> ``Q: what did delilah do to samson 's hair ?``

> ``Intent: retrieve_information``
> ``{'Question': "what did delilah do to samson's hair",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': "delilah do to samson's hair"}``
> ``___``
> ``Q: what is her profession ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is her profession',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'her profession'}``
> ``___``
> ``Q: what mammal of north america is the world 's longest-lived for its size ?``

> ``Intent: describe_attribute``
> ``{'Question': "what mammal of north america is the world's longest-lived for "``
>              ``'its size',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': "mammal of north america is the world's longest-lived",``
>  ``'thing': 'its size'}``
> ``___``
> ``Q: what was the name of the `` little rascals '' dog ?``

> ``Intent: describe_attribute``
> ``{'Question': "what was the name of the  little rascals'' dog",``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the name',``
>  ``'thing': "the  little rascals'' dog"}``
> ``___``
> ``Q: what are two plants that clothes are made from ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what are two plants that clothes are made from',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'two plants that clothes are made from'}``
> ``___``
> ``Q: why are humans living beings?``

> ``Intent: explanation``
> ``{'Question': 'why are humans living beings',``
>  ``'QuestionIntent': 'explanation',``
>  ``'statement': 'humans living beings'}``
> ``___``
> ``Q: what is the chromosome number of an elephant ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the chromosome number of an elephant',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the chromosome number',``
>  ``'thing': 'an elephant'}``
> ``___``
> ``Q: who was hitler 's minister of propaganda ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who was hitler's minister of propaganda",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': "was hitler's minister",``
>  ``'thing': 'propaganda'}``
> ``___``
> ``Q: what body of water does the danube river flow into ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what body of water does the danube river flow into',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'body of water',``
>  ``'thing': 'the danube river flow into'}``
> ``___``
> ``Q: what american poet wrote : `` good fences make good neighbors '' ?``

> ``Intent: retrieve_information``
> ``{'Question': "what american poet wrote :  good fences make good neighbors''",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'american poet wrote :  good fences make good neighbors'}``
> ``___``
> ``Q: who kept the most famous diary in the english language ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who kept the most famous diary in the english language',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'kept the most famous diary',``
>  ``'thing': 'the english language'}``
> ``___``
> ``Q: who was the first american poet to win the nobel prize for literature , in 1948 ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the first american poet to win the nobel prize for '``
>              ``'literature  in 1948',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the first american poet',``
>  ``'thing': 'win the nobel prize for literature  in 1948'}``
> ``___``
> ``Q: what cocktail do you concoct with whisky and sweet vermouth ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what cocktail do you concoct with whisky and sweet vermouth',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'cocktail do you concoct with whisky and sweet vermouth'}``
> ``___``
> ``Q: who is the fastest guitarist ?``

> ``Intent: assign_entity``
> ``{'Question': 'who is the fastest guitarist',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'is the fastest guitarist'}``
> ``___``
> ``Q: how can i find a list of celebrities ' real names ?``

> ``Intent: step_by_step``
> ``{'Question': "how can i find a list of celebrities' real names",``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': "find list celebrities' real names"}``
> ``___``
> ``Q: when did the neanderthal man live ?``

> ``Intent: time``
> ``{'Question': 'when did the neanderthal man live',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the neanderthal man live'}``
> ``___``
> ``Q: is there an expiration date on any of the tests ?``

> ``Intent: confirm``
> ``{'Question': 'is there an expiration date on any of the tests',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'an expiration date on any of the tests'}``
> ``___``
> ``Q: what fowl grabs the spotlight after the chinese year of the monkey ?``

> ``Intent: relate_attributes``
> ``{'Question': 'what fowl grabs the spotlight after the chinese year of the '``
>              ``'monkey',``
>  ``'QuestionIntent': 'relate_attributes',``
>  ``'property': 'the monkey',``
>  ``'thing': 'fowl grabs the spotlight after the chinese year'}``
> ``___``
> ``Q: who asked you to do the loco-motion with her in 1962 ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who asked you to do the loco-motion with her in 1962',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'asked you',``
>  ``'thing': 'do the loco-motion with her in 1962'}``
> ``___``
> ``Q: how long does it take for spider-man 's web to evaporate ?``

> ``Intent: duration``
> ``{'Question': "how long does it take for spider-man's web to evaporate",``
>  ``'QuestionIntent': 'duration',``
>  ``'statement': "does it take for spider-man's web to evaporate"}``
> ``___``
> ``Q: where can i find a person 's address from a telephone number ?``

> ``Intent: place``
> ``{'Question': "where can i find a person's address from a telephone number",``
>  ``'QuestionIntent': 'place',``
>  ``'thing': "can i find a person's address from a telephone number"}``
> ``___``
> ``Q: when reading classified ads , what does eenty : other stand for ?``

> ``Intent: relate_time_and_thing``
> ``{'Question': 'when reading classified ads  what does eenty : other stand for',``
>  ``'QuestionIntent': 'relate_time_and_thing',``
>  ``'thing': 'does eenty : other stand for',``
>  ``'time': 'reading classified ads'}``
> ``___``
> ``Q: who is colin powell ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is colin powell',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is col',``
>  ``'thing': 'powell'}``
> ``___``
> ``Q: whose funeral train traveled from washington d.c. to springfield , illinois ?``

> ``Intent: responsible_entity``
> ``{'Question': 'whose funeral train traveled from washington d.c. to '``
>              ``'springfield  illinois',``
>  ``'QuestionIntent': 'responsible_entity',``
>  ``'thing': 'funeral train traveled from washington d.c. to springfield  '``
>           ``'illinois'}``
> ``___``
> ``Q: where does chocolate come from ?``

> ``Intent: place``
> ``{'Question': 'where does chocolate come from',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'chocolate come from'}``
> ``___``
> ``Q: what is the most heavily caffeinated soft drink ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is the most heavily caffeinated soft drink',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the most heavily caffeinated soft drink'}``
> ``___``
> ``Q: how does a rainbow form ?``

> ``Intent: explanation``
> ``{'Question': 'how does a rainbow form',``
>  ``'QuestionIntent': 'explanation',``
>  ``'statement': 'a rainbow form'}``
> ``___``
> ``Q: what party was winston churchill a member of ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what party was winston churchill a member of',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'churchill a member of',``
>  ``'thing': 'party was winst'}``
> ``___``
> ``Q: who was shot in the back during a poker game in deadwood , the dakota territory ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was shot in the back during a poker game in deadwood  the '``
>              ``'dakota territory',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was shot',``
>  ``'thing': 'the back during a poker game in deadwood  the dakota territory'}``
> ``___``
> ``Q: what is the belt of low pressure around the equator called ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the belt of low pressure around the equator called',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the belt',``
>  ``'thing': 'low pressure around the equator called'}``
> ``___``
> ``Q: what army was founded by william booth and his wife catherine ?``

> ``Intent: select_option``
> ``{'Question': 'what army was founded by william booth and his wife catherine',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'army was founded by william booth and h',``
>  ``'property': 'wife catherine'}``
> ``___``
> ``Q: what is the name of the tallest mountain in the world ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the name of the tallest mountain in the world',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the name',``
>  ``'thing': 'the tallest mountain in the world'}``
> ``___``
> ``Q: what kind of animals are dorsets , lincolns , oxfords and southdowns ?``

> ``Intent: relate_attributes``
> ``{'Question': 'what kind of animals are dorsets  lincolns  oxfords and '``
>              ``'southdowns',``
>  ``'QuestionIntent': 'relate_attributes',``
>  ``'property': 'animals are dorsets  lincolns  oxfords and southdowns',``
>  ``'thing': 'kind'}``
> ``___``
> ``Q: who played the title role in i was a teenage werewolf ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who played the title role in i was a teenage werewolf',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'played the title role',``
>  ``'thing': 'i was a teenage werewolf'}``
> ``___``
> ``Q: what actor 's autobiography is titled all my yesterdays ?``

> ``Intent: select_option``
> ``{'Question': "what actor's autobiography is titled all my yesterdays",``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': "actor's autobiography",``
>  ``'property': 'titled all my yesterdays'}``
> ``___``
> ``Q: what is grenada 's main commodity export ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': "what is grenada's main commodity export",``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'commodity export',``
>  ``'thing': "is grenada's ma"}``
> ``___``
> ``Q: what is the telephone number for the university of kentucky ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the telephone number for the university of kentucky',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the telephone number for the university',``
>  ``'thing': 'kentucky'}``
> ``___``
> ``Q: when was the g7 group of nations formed ?``

> ``Intent: time``
> ``{'Question': 'when was the g7 group of nations formed',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the g7 group of nations formed'}``
> ``___``
> ``Q: who patented the first phonograph ?``

> ``Intent: assign_entity``
> ``{'Question': 'who patented the first phonograph',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'patented the first phonograph'}``
> ``___``
> ``Q: what instrument is ray charles best known for playing ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what instrument is ray charles best known for playing',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'instrument is ray charles best known',``
>  ``'thing': 'playing'}``
> ``___``
> ``Q: how many boys play the game in winslow homer 's 1872 painting snap the whip ?``

> ``Intent: quantity``
> ``{'Question': "how many boys play the game in winslow homer's 1872 painting "``
>              ``'snap the whip',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': "boys play the game in winslow homer's 1872 painting snap the whip"}``
> ``___``
> ``Q: who was the first host of person to person ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the first host of person to person',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the first host',``
>  ``'thing': 'person to person'}``
> ``___``
> ``Q: what 's the origin of the word ` news ' ?``

> ``Intent: relate_attributes``
> ``{'Question': "what's the origin of the word  news'",``
>  ``'QuestionIntent': 'relate_attributes',``
>  ``'property': 'the word  news',``
>  ``'thing': 's the origin'}``
> ``___``
> ``Q: what does the abbreviation aids stand for ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what does the abbreviation aids stand for',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the abbreviation aids stand for'}``
> ``___``
> ``Q: when did the `` star-spangled banner '' become the national anthem ?``

> ``Intent: time``
> ``{'Question': "when did the  star-spangled banner'' become the national anthem",``
>  ``'QuestionIntent': 'time',``
>  ``'thing': "the  star-spangled banner'' become the national anthem"}``
> ``___``
> ``Q: what time does the train arrive ?``

> ``Intent: time``
> ``{'Question': 'what time does the train arrive',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the train arrive'}``
> ``___``
> ``Q: what 's the literary term for a play on words ?``

> ``Intent: describe_attribute``
> ``{'Question': "what's the literary term for a play on words",``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 's the literary term',``
>  ``'thing': 'a play on words'}``
> ``___``
> ``Q: how do you look up criminal records on the internet ?``

> ``Intent: step_by_step``
> ``{'Question': 'how do you look up criminal records on the internet',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'you look up criminal records on internet'}``
> ``___``
> ``Q: what field sport did dentist william beers promote and write a standard book of rules for ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what field sport did dentist william beers promote and write a '``
>              ``'standard book of rules for',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'field sport',``
>  ``'thing': 'dentist william beers promote and write a standard book of rules '``
>           ``'for'}``
> ``___``
> ``Q: who was the first taiwanese president ?``

> ``Intent: assign_entity``
> ``{'Question': 'who was the first taiwanese president',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'was the first taiwanese president'}``
> ``___``
> ``Q: do you agree that dogs are animals?``

> ``Intent: confirm``
> ``{'Question': 'do you agree that dogs are animals',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'that dogs are animals',``
>  ``'thing': 'you'}``
> ``___``
> ``Q: who 's baby was sweet pea on the popeye cartoon ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who's baby was sweet pea on the popeye cartoon",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 's baby was sweet pea',``
>  ``'thing': 'the popeye cartoon'}``
> ``___``
> ``Q: what causes the body to shiver in cold temperatures ?``

> ``Intent: causal_attribute``
> ``{'Question': 'what causes the body to shiver in cold temperatures',``
>  ``'QuestionIntent': 'causal_attribute',``
>  ``'effect': 'the body to shiver in cold temperatures'}``
> ``___``
> ``Q: when was the first barbie produced ?``

> ``Intent: time``
> ``{'Question': 'when was the first barbie produced',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the first barbie produced'}``
> ``___``
> ``Q: what 's an auberge in france ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': "what's an auberge in france",``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'france',``
>  ``'thing': 's an auberge'}``
> ``___``
> ``Q: who painted `` soft self-portrait with grilled bacon '' ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who painted  soft self-portrait with grilled bacon''",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'painted  soft self-portrait',``
>  ``'thing': 'grilled bacon'}``
> ``___``
> ``Q: what are hook worms ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what are hook worms',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'hook worms'}``
> ``___``
> ``Q: what 2 statues did france give to other countries ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what 2 statues did france give to other countries',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': '2 statues',``
>  ``'thing': 'france give to other countries'}``
> ``___``
> ``Q: what south korean city is served by kimpo international airport ?``

> ``Intent: select_option``
> ``{'Question': 'what south korean city is served by kimpo international airport',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'south korean city',``
>  ``'property': 'served by kimpo international airport'}``
> ``___``
> ``Q: what was the only country you were allowed to drive into israel from in 1979 ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what was the only country you were allowed to drive into israel '``
>              ``'from in 1979',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'in 1979',``
>  ``'thing': 'was the only country you were allowed to drive into israel'}``
> ``___``
> ``Q: can more than one water source be tested ?``

> ``Intent: hability_check``
> ``{'Question': 'can more than one water source be tested',``
>  ``'QuestionIntent': 'hability_check',``
>  ``'hability': 'tested',``
>  ``'thing': 'more than one water source'}``
> ``___``
> ``Q: do these work on induction cooktops ?``

> ``Intent: confirm``
> ``{'Question': 'do these work on induction cooktops',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'work on induction cooktops'}``
> ``___``
> ``Q: name a movie about the sioux indians starring kevin costner . ?``

> ``Intent: example``
> ``{'Question': 'name a movie about the sioux indians starring kevin costner .',``
>  ``'QuestionIntent': 'example',``
>  ``'thing': 'a movie about the sioux indians starring kevin costner'}``
> ``___``
> ``Q: what 's the sacred river of india ?``

> ``Intent: relate_attributes``
> ``{'Question': "what's the sacred river of india",``
>  ``'QuestionIntent': 'relate_attributes',``
>  ``'property': 'india',``
>  ``'thing': 's the sacred river'}``
> ``___``
> ``Q: what does an average daycare provider get paid in new england ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what does an average daycare provider get paid in new england',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'an average daycare provider get paid in new england'}``
> ``___``
> ``Q: who wrote the book , `` song of solomon '' ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who wrote the book   song of solomon''",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'wrote the book   song',``
>  ``'thing': 'solomon'}``
> ``___``
> ``Q: what happened during the blackhawk indian war of 1832 ?``

> ``Intent: relate_time_and_thing``
> ``{'Question': 'what happened during the blackhawk indian war of 1832',``
>  ``'QuestionIntent': 'relate_time_and_thing',``
>  ``'thing': 'happened',``
>  ``'time': 'the blackhawk indian war of 1832'}``
> ``___``
> ``Q: what attracts tourists to reims ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what attracts tourists to reims',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'attracts tourists to reims'}``
> ``___``
> ``Q: who is mia farrow 's mother ?``

> ``Intent: assign_entity``
> ``{'Question': "who is mia farrow's mother",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': "is mia farrow's mother"}``
> ``___``
> ``Q: who took the toys donated for the doodyville orphans ' fund and kept them for himself ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who took the toys donated for the doodyville orphans' fund and "``
>              ``'kept them for himself',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'took the toys donated',``
>  ``'thing': "the doodyville orphans' fund and kept them for himself"}``
> ``___``
> ``Q: who was the first black performer to have his own network tv show ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the first black performer to have his own network tv '``
>              ``'show',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the first black performer',``
>  ``'thing': 'have his own network tv show'}``
> ``___``
> ``Q: where was george washington born ?``

> ``Intent: place``
> ``{'Question': 'where was george washington born',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'george washington born'}``
> ``___``
> ``Q: what is a female rabbit called ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is a female rabbit called',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'a female rabbit called'}``
> ``___``
> ``Q: who portrayed `` the man without a face '' in the movie of the same name ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who portrayed  the man without a face'' in the movie of the same "``
>              ``'name',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'portrayed  the man without a face',``
>  ``'thing': 'the movie of the same name'}``
> ``___``
> ``Q: who is the antichrist ?``

> ``Intent: assign_entity``
> ``{'Question': 'who is the antichrist',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'is the antichrist'}``
> ``___``
> ``Q: what is `` nine inch nails '' ?``

> ``Intent: retrieve_information``
> ``{'Question': "what is  nine inch nails''",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'nine inch nails'}``
> ``___``
> ``Q: who created `` the muppets '' ?``

> ``Intent: assign_entity``
> ``{'Question': "who created  the muppets''",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'created  the muppets'}``
> ``___``
> ``Q: on average , how many miles are there to the moon ?``

> ``Intent: quantity``
> ``{'Question': '  how many miles are there to the moon',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'miles are there to the moon'}``
> ``___``
> ``Q: who is the youngest of the beatles ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is the youngest of the beatles',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is the youngest',``
>  ``'thing': 'the beatles'}``
> ``___``
> ``Q: what are halloween 's colors ?``

> ``Intent: retrieve_information``
> ``{'Question': "what are halloween's colors",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': "halloween's colors"}``
> ``___``
> ``Q: who is section manager for guidance and control systems at jpl ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is section manager for guidance and control systems at jpl',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is secti',``
>  ``'thing': 'manager for guidance and control systems at jpl'}``
> ``___``
> ``Q: are the last two numbers the gal ?``

> ``Intent: confirm``
> ``{'Question': 'are the last two numbers the gal',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'last two numbers the gal'}``
> ``___``
> ``Q: in what religion was isis the nature goddess ?``

> ``Intent: select_option``
> ``{'Question': 'in what religion was isis the nature goddess',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'religion was isis the nature goddess'}``
> ``___``
> ``Q: who was the last u.s. president to reinstate selective service registration ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the last u.s. president to reinstate selective service '``
>              ``'registration',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the last u.s. president',``
>  ``'thing': 'reinstate selective service registration'}``
> ``___``
> ``Q: who was the author of `` john brown 's body '' ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who was the author of  john brown's body''",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the author',``
>  ``'thing': "john brown's body"}``
> ``___``
> ``Q: who was the king who was forced to agree to the magna carta ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the king who was forced to agree to the magna carta',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the king',``
>  ``'thing': 'was forced to agree to the magna carta'}``
> ``___``
> ``Q: how is energy created ?``

> ``Intent: step_by_step``
> ``{'Question': 'how is energy created',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'energy created'}``
> ``___``
> ``Q: where is mozambique located ?``

> ``Intent: place``
> ``{'Question': 'where is mozambique located',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'mozambique'}``
> ``___``
> ``Q: which bloom county resident wreaks havoc with a computer ?``

> ``Intent: select_option``
> ``{'Question': 'which bloom county resident wreaks havoc with a computer',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'bloom county resident wreaks havoc with a computer'}``
> ``___``
> ``Q: what chemicals are used in lethal injection ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what chemicals are used in lethal injection',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'lethal injection',``
>  ``'thing': 'chemicals are used'}``
> ``___``
> ``Q: who was randy steven craft 's lawyer ?``

> ``Intent: assign_entity``
> ``{'Question': "who was randy steven craft's lawyer",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': "was randy steven craft's lawyer"}``
> ``___``
> ``Q: how do i start a bank ?``

> ``Intent: step_by_step``
> ``{'Question': 'how do i start a bank',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'start bank'}``
> ``___``
> ``Q: what arch can you see from the place de la concorde ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what arch can you see from the place de la concorde',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'the place de la concorde',``
>  ``'thing': 'arch can you see'}``
> ``___``
> ``Q: who was jean nicolet ?``

> ``Intent: assign_entity``
> ``{'Question': 'who was jean nicolet',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'was jean nicolet'}``
> ``___``
> ``Q: who is the author of the book , `` the iron lady : a biography of margaret thatcher '' ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is the author of the book   the iron lady : a biography of '``
>              ``"margaret thatcher''",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is the author',``
>  ``'thing': 'the book   the iron lady : a biography of margaret thatcher'}``
> ``___``
> ``Q: italy is the largest producer of what ?``

> ``Intent: select_option``
> ``{'Question': 'italy is the largest producer of what',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'italy',``
>  ``'property': 'the largest producer'}``
> ``___``
> ``Q: does it have a colour indicator ?``

> ``Intent: property_check``
> ``{'Question': 'does it have a colour indicator',``
>  ``'QuestionIntent': 'property_check',``
>  ``'property': 'a colour indicator'}``
> ``___``
> ``Q: what country has the most time zones , with 11 ?``

> ``Intent: place``
> ``{'Question': 'what country has the most time zones  with 11',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'has the most time zones  with 11'}``
> ``___``
> ``Q: what language is mostly spoken in brazil ?``

> ``Intent: select_option``
> ``{'Question': 'what language is mostly spoken in brazil',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'language',``
>  ``'property': 'mostly spoken in brazil'}``
> ``___``
> ``Q: what is the history of skateboarding ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the history of skateboarding',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the history',``
>  ``'thing': 'skateboarding'}``
> ``___``
> ``Q: is this possible ?``

> ``Intent: confirm``
> ``{'Question': 'is this possible',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'possible'}``
> ``___``
> ``Q: what 's the term for a bet before cards are dealt ?``

> ``Intent: describe_attribute``
> ``{'Question': "what's the term for a bet before cards are dealt",``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 's the term',``
>  ``'thing': 'a bet before cards are dealt'}``
> ``___``
> ``Q: is this model for the #1855 holmes humidifier ?``

> ``Intent: confirm``
> ``{'Question': 'is this model for the #1855 holmes humidifier',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'model for the #1855 holmes humidifier'}``
> ``___``
> ``Q: who made the largest cocaine seizure in ventura county history ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who made the largest cocaine seizure in ventura county history',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'made the largest cocaine seizure',``
>  ``'thing': 'ventura county history'}``
> ``___``
> ``Q: who is the superstar in rent-a-cars ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is the superstar in rent-a-cars',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is the superstar',``
>  ``'thing': 'rent-a-cars'}``
> ``___``
> ``Q: what is the leading pecan and peanut growing state ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is the leading pecan and peanut growing state',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the leading pecan and peanut growing state'}``
> ``___``
> ``Q: what famous model was married to billy joel ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what famous model was married to billy joel',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'famous model w',``
>  ``'thing': 'married to billy joel'}``
> ``___``
> ``Q: what does inuit and eskimo mean ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what does inuit and eskimo mean',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'inuit and eskimo mean'}``
> ``___``
> ``Q: when did iraqi troops invade kuwait ?``

> ``Intent: time``
> ``{'Question': 'when did iraqi troops invade kuwait',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'iraqi troops invade kuwait'}``
> ``___``
> ``Q: what do you get by adding lactobacillus bulgaricus to milk ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what do you get by adding lactobacillus bulgaricus to milk',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'you get by adding lactobacillus bulgaricus to milk'}``
> ``___``
> ``Q: what level of government or governmental agency is responsible for dealing with racism ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what level of government or governmental agency is responsible '``
>              ``'for dealing with racism',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'level of government or governmental agency is responsible',``
>  ``'thing': 'dealing with racism'}``
> ``___``
> ``Q: is it made in usa ?``

> ``Intent: confirm_location``
> ``{'Question': 'is it made in usa',``
>  ``'QuestionIntent': 'confirm_location',``
>  ``'location': 'usa',``
>  ``'thing': 'it made'}``
> ``___``
> ``Q: who is snoopy 's arch-enemy ?``

> ``Intent: assign_entity``
> ``{'Question': "who is snoopy's arch-enemy",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': "is snoopy's arch-enemy"}``
> ``___``
> ``Q: what was the name of the sitcom that alyssa milano starred in with tony danza ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what was the name of the sitcom that alyssa milano starred in '``
>              ``'with tony danza',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the name',``
>  ``'thing': 'the sitcom that alyssa milano starred in with tony danza'}``
> ``___``
> ``Q: what dangles over the tongue from the palate ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what dangles over the tongue from the palate',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'the palate',``
>  ``'thing': 'dangles over the tongue'}``
> ``___``
> ``Q: would this work on a 2008 ford edge with a naked roof ?``

> ``Intent: confirm``
> ``{'Question': 'would this work on a 2008 ford edge with a naked roof',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'work on a 2008 ford edge with a naked roof'}``
> ``___``
> ``Q: what 's the longest river in the world ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': "what's the longest river in the world",``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'the world',``
>  ``'thing': 's the longest river'}``
> ``___``
> ``Q: how do you determine heating requirements for your home ?``

> ``Intent: step_by_step``
> ``{'Question': 'how do you determine heating requirements for your home',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'you determine heating requirements home'}``
> ``___``
> ``Q: what is a fear of thunder ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is a fear of thunder',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'a fear',``
>  ``'thing': 'thunder'}``
> ``___``
> ``Q: what time do you go to the school ?``

> ``Intent: time``
> ``{'Question': 'what time do you go to the school',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'you go to the school'}``
> ``___``
> ``Q: how many quarters equal a pound ?``

> ``Intent: quantity``
> ``{'Question': 'how many quarters equal a pound',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'quarters equal a pound'}``
> ``___``
> ``Q: what is the `` 7-minute cigarette '' ?``

> ``Intent: retrieve_information``
> ``{'Question': "what is the  7-minute cigarette''",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the  7-minute cigarette'}``
> ``___``
> ``Q: what therapy attempts to elicit the `` primal scream '' ?``

> ``Intent: causal_attribute``
> ``{'Question': "what therapy attempts to elicit the  primal scream''",``
>  ``'QuestionIntent': 'causal_attribute',``
>  ``'effect': 'elicit the  primal scream',``
>  ``'thing': 'therapy'}``
> ``___``
> ``Q: what is the most common kind of skin cancer in the u.s. ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the most common kind of skin cancer in the u.s.',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the most common kind',``
>  ``'thing': 'skin cancer in the u.s'}``
> ``___``
> ``Q: what u.s. state borders illinois to the north ?``

> ``Intent: place``
> ``{'Question': 'what u.s. state borders illinois to the north',``
>  ``'QuestionIntent': 'place',``
>  ``'property': 'to the north',``
>  ``'thing': 'borders illino'}``
> ``___``
> ``Q: how fast does the fastest car go ?``

> ``Intent: unknown``
> ``{'Question': 'how fast does the fastest car go', 'QuestionIntent': 'unknown'}``
> ``___``
> ``Q: who was charles lindbergh 's wife ?``

> ``Intent: assign_entity``
> ``{'Question': "who was charles lindbergh's wife",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': "was charles lindbergh's wife"}``
> ``___``
> ``Q: who portrayed w.c. fields in the film w.c. fields and me ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who portrayed w.c. fields in the film w.c. fields and me',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'portrayed w.c. fields',``
>  ``'thing': 'the film w.c. fields and me'}``
> ``___``
> ``Q: who is the prime minister of japan ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is the prime minister of japan',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is the prime minister',``
>  ``'thing': 'japan'}``
> ``___``
> ``Q: who wrote `` the pit and the pendulum '' ?``

> ``Intent: assign_entity``
> ``{'Question': "who wrote  the pit and the pendulum''",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'wrote  the pit and the pendulum'}``
> ``___``
> ``Q: who was the supreme god of germanic religion ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the supreme god of germanic religion',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the supreme god',``
>  ``'thing': 'germanic religion'}``
> ``___``
> ``Q: what former president 's daughter has written a book titled murder in the white house ?``

> ``Intent: select_option``
> ``{'Question': "what former president's daughter has written a book titled "``
>              ``'murder in the white house',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': "former president's daughter",``
>  ``'property': 'written a book titled murder in the white house'}``
> ``___``
> ``Q: what russian master spy lived in the u.s. under the name emil goldfus ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what russian master spy lived in the u.s. under the name emil '``
>              ``'goldfus',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'the u.s. under the name emil goldfus',``
>  ``'thing': 'russian master spy lived'}``
> ``___``
> ``Q: can i get it in india ?``

> ``Intent: confirm``
> ``{'Question': 'can i get it in india',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'get it in india'}``
> ``___``
> ``Q: the corpus callosum is in what part of the body ?``

> ``Intent: unknown``
> ``{'Question': 'the corpus callosum is in what part of the body',``
>  ``'QuestionIntent': 'unknown'}``
> ``___``
> ``Q: who portrayed vincent van gogh in lust for life ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who portrayed vincent van gogh in lust for life',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'portrayed vincent van gogh',``
>  ``'thing': 'lust for life'}``
> ``___``
> ``Q: who is shirley maclaine ?``

> ``Intent: assign_entity``
> ``{'Question': 'who is shirley maclaine',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'is shirley maclaine'}``
> ``___``
> ``Q: when is a woman most fertile ?``

> ``Intent: time``
> ``{'Question': 'when is a woman most fertile',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'a woman most fertile'}``
> ``___``
> ``Q: which company that manufactures video-game hardware sells the `` super system '' ?``

> ``Intent: select_option``
> ``{'Question': 'which company that manufactures video-game hardware sells the  '``
>              ``"super system''",``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'company that manufactures video-game hardware sells the  super '``
>            ``'system'}``
> ``___``
> ``Q: who did dita beard work for ?``

> ``Intent: assign_entity``
> ``{'Question': 'who did dita beard work for',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'did dita beard work for'}``
> ``___``
> ``Q: who is the owner of cnn ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is the owner of cnn',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is the owner',``
>  ``'thing': 'cnn'}``
> ``___``
> ``Q: what are the first names of rowan and martin , the stars of tv 's laugh-in ?``

> ``Intent: describe_attribute``
> ``{'Question': "what are the first names of rowan and martin  the stars of tv's "``
>              ``'laugh-in',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the first names',``
>  ``'thing': "rowan and martin  the stars of tv's laugh-in"}``
> ``___``
> ``Q: will this one work to replace the badger 1 1/3 hp ?``

> ``Intent: confirm``
> ``{'Question': 'will this one work to replace the badger 1 1/3 hp',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'one work to replace the badger 1 1/3 hp'}``
> ``___``
> ``Q: who 's the twin brother of the greek goddess artemis ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who's the twin brother of the greek goddess artemis",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 's the tw',``
>  ``'thing': 'brother of the greek goddess artemis'}``
> ``___``
> ``Q: who played humpty dumpty in the 1933 film alice in wonderland ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who played humpty dumpty in the 1933 film alice in wonderland',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'played humpty dumpty',``
>  ``'thing': 'the 1933 film alice in wonderland'}``
> ``___``
> ``Q: what relative of the racoon is sometimes known as the cat-bear ?``

> ``Intent: select_option``
> ``{'Question': 'what relative of the racoon is sometimes known as the cat-bear',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'relative of the racoon',``
>  ``'property': 'sometimes known as the cat-bear'}``
> ``___``
> ``Q: who founded the first aerodynamics laboratory in 1912 ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who founded the first aerodynamics laboratory in 1912',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'founded the first aerodynamics laboratory',``
>  ``'thing': '1912'}``
> ``___``
> ``Q: when did theo rousseau paint the `` forest of fontaine '' ?``

> ``Intent: time``
> ``{'Question': "when did theo rousseau paint the  forest of fontaine''",``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'theo rousseau paint the  forest of fontaine'}``
> ``___``
> ``Q: what singer 's theme song was when the moon comes over the mountain ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': "what singer's theme song was when the moon comes over the "``
>              ``'mountain',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'comes over the mountain',``
>  ``'thing': "singer's theme song was when the mo"}``
> ``___``
> ``Q: what is the fear of being loved ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the fear of being loved',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the fear',``
>  ``'thing': 'being loved'}``
> ``___``
> ``Q: what year did hitler die ?``

> ``Intent: time``
> ``{'Question': 'what year did hitler die',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'hitler die'}``
> ``___``
> ``Q: how many home runs did lou gehrig have during his career ?``

> ``Intent: quantity``
> ``{'Question': 'how many home runs did lou gehrig have during his career',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'home runs did lou gehrig have during his career'}``
> ``___``
> ``Q: how long ago was sunrise?``

> ``Intent: duration``
> ``{'Question': 'how long ago was sunrise',``
>  ``'QuestionIntent': 'duration',``
>  ``'statement': 'ago was sunrise'}``
> ``___``
> ``Q: where was the ligurian republic , 1797-185 , ?``

> ``Intent: place``
> ``{'Question': 'where was the ligurian republic  1797-185',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'the ligurian republic  1797-185'}``
> ``___``
> ``Q: what contemptible scoundrel stole the cork from my lunch ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what contemptible scoundrel stole the cork from my lunch',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'my lunch',``
>  ``'thing': 'contemptible scoundrel stole the cork'}``
> ``___``
> ``Q: when was the women 's suffrage amendment ratified ?``

> ``Intent: time``
> ``{'Question': "when was the women's suffrage amendment ratified",``
>  ``'QuestionIntent': 'time',``
>  ``'thing': "the women's suffrage amendment ratified"}``
> ``___``
> ``Q: what crooner joined the andrews sisters for pistol packin mama ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what crooner joined the andrews sisters for pistol packin mama',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'crooner joined the andrews sisters',``
>  ``'thing': 'pistol packin mama'}``
> ``___``
> ``Q: who delivered his last newscast on march 6 , 1981 ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who delivered his last newscast on march 6  1981',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'delivered his last newscast',``
>  ``'thing': 'march 6  1981'}``
> ``___``
> ``Q: where can i find the best free evidence for debate about russia ?``

> ``Intent: place``
> ``{'Question': 'where can i find the best free evidence for debate about russia',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'can i find the best free evidence for debate about russia'}``
> ``___``
> ``Q: who is dear abby ?``

> ``Intent: assign_entity``
> ``{'Question': 'who is dear abby',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'is dear abby'}``
> ``___``
> ``Q: can this be used on gas stove when making polenta which needs low heat. ?``

> ``Intent: confirm``
> ``{'Question': 'can this be used on gas stove when making polenta which needs '``
>              ``'low heat.',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'be used on gas stove when making polenta which needs low heat'}``
> ``___``
> ``Q: who declared : `` i think i 'll go out and milk the elk '' ?``

> ``Intent: assign_entity``
> ``{'Question': "who declared :  i think i'll go out and milk the elk''",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': "declared :  i think i'll go out and milk the elk"}``
> ``___``
> ``Q: what is the abbreviation for micro ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what is the abbreviation for micro',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'for micro',``
>  ``'thing': 'is the abbreviati'}``
> ``___``
> ``Q: who played emperor palpatine in star wars ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who played emperor palpatine in star wars',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'played emperor palpatine',``
>  ``'thing': 'star wars'}``
> ``___``
> ``Q: what is the contents of proposition 98 ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the contents of proposition 98',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the contents',``
>  ``'thing': 'proposition 98'}``
> ``___``
> ``Q: does it work with kenmore humidifier?``

> ``Intent: confirm``
> ``{'Question': 'does it work with kenmore humidifier',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'work with kenmore humidifier'}``
> ``___``
> ``Q: what piano company claims its product is the `` instrument of the immortals '' ?``

> ``Intent: select_option``
> ``{'Question': 'what piano company claims its product is the  instrument of the '``
>              ``"immortals''",``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'piano company claims its product',``
>  ``'property': 'the  instrument of the immortals'}``
> ``___``
> ``Q: how do you make a paintball ?``

> ``Intent: step_by_step``
> ``{'Question': 'how do you make a paintball',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'you make paintball'}``
> ``___``
> ``Q: what sport is chris jogis a top player of ?``

> ``Intent: select_option``
> ``{'Question': 'what sport is chris jogis a top player of',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'sport',``
>  ``'property': 'chris jogis a top player of'}``
> ``___``
> ``Q: who was the inventor of silly putty ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the inventor of silly putty',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the inventor',``
>  ``'thing': 'silly putty'}``
> ``___``
> ``Q: who portrayed carl bernstein in all the president 's men ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who portrayed carl bernstein in all the president's men",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'portrayed carl bernste',``
>  ``'thing': "in all the president's men"}``
> ``___``
> ``Q: what percent liked thatcher after she had been in power for a decade ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what percent liked thatcher after she had been in power for a '``
>              ``'decade',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'power for a decade',``
>  ``'thing': 'percent liked thatcher after she had been'}``
> ``___``
> ``Q: who was america 's first public enemy no. 1 ?``

> ``Intent: assign_entity``
> ``{'Question': "who was america's first public enemy no. 1",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': "was america's first public enemy no. 1"}``
> ``___``
> ``Q: who is robin williams ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is robin williams',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is rob',``
>  ``'thing': 'williams'}``
> ``___``
> ``Q: who was the first person inducted into the u.s. swimming hall of fame ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the first person inducted into the u.s. swimming hall of '``
>              ``'fame',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the first pers',``
>  ``'thing': 'inducted into the u.s. swimming hall of fame'}``
> ``___``
> ``Q: what barroom judge called himself the law west of the pecos ?``

> ``Intent: relate_attributes``
> ``{'Question': 'what barroom judge called himself the law west of the pecos',``
>  ``'QuestionIntent': 'relate_attributes',``
>  ``'property': 'the pecos',``
>  ``'thing': 'barroom judge called himself the law west'}``
> ``___``
> ``Q: what are the rites accompanying the circumcision of a newly born-child in judaism called ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what are the rites accompanying the circumcision of a newly '``
>              ``'born-child in judaism called',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the rites accompanying the circumcision',``
>  ``'thing': 'a newly born-child in judaism called'}``
> ``___``
> ``Q: can this filter remove all mold spores ?``

> ``Intent: confirm``
> ``{'Question': 'can this filter remove all mold spores',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'filter remove all mold spores'}``
> ``___``
> ``Q: what was cash-conscious colonel edwin l. drake the first to drill ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what was cash-conscious colonel edwin l. drake the first to '``
>              ``'drill',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'cash-conscious colonel edwin l. drake the first to drill'}``
> ``___``
> ``Q: who should i call to get a tour of the new york stock exchange ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who should i call to get a tour of the new york stock exchange',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'should i call',``
>  ``'thing': 'get a tour of the new york stock exchange'}``
> ``___``
> ``Q: who was named admiral of the ocean seas and viceroy and governor general of all the islands he might discover , and also granted 10-? of all profits of his voyage .``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was named admiral of the ocean seas and viceroy and governor '``
>              ``'general of all the islands he might discover  and also granted '``
>              ``'10- of all profits of his voyage .',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was named admiral',``
>  ``'thing': 'the ocean seas and viceroy and governor general of all the islands '``
>           ``'he might discover  and also granted 10- of all profits of his '``
>           ``'voyage'}``
> ``___``
> ``Q: who invented the pull-tab opener on cans ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who invented the pull-tab opener on cans',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'invented the pull-tab opener',``
>  ``'thing': 'cans'}``
> ``___``
> ``Q: what is the jewish bible called ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is the jewish bible called',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the jewish bible called'}``
> ``___``
> ``Q: what country has the largest sheep population ?``

> ``Intent: place``
> ``{'Question': 'what country has the largest sheep population',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'has the largest sheep population'}``
> ``___``
> ``Q: what deck of cards includes the wheel of fortune , the lovers , and death ?``

> ``Intent: relate_attributes``
> ``{'Question': 'what deck of cards includes the wheel of fortune  the lovers  '``
>              ``'and death',``
>  ``'QuestionIntent': 'relate_attributes',``
>  ``'property': 'cards includes the wheel of fortune  the lovers  and death',``
>  ``'thing': 'deck'}``
> ``___``
> ``Q: who killed gandhi ?``

> ``Intent: assign_entity``
> ``{'Question': 'who killed gandhi',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'killed gandhi'}``
> ``___``
> ``Q: who wrote sons and lovers ?``

> ``Intent: assign_entity``
> ``{'Question': 'who wrote sons and lovers',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'wrote sons and lovers'}``
> ``___``
> ``Q: who is samuel f. pickering ?``

> ``Intent: assign_entity``
> ``{'Question': 'who is samuel f. pickering',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'is samuel f. pickering'}``
> ``___``
> ``Q: what was einstein 's iq ?``

> ``Intent: retrieve_information``
> ``{'Question': "what was einstein's iq",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': "einstein's iq"}``
> ``___``
> ``Q: when do mormons believe christ was born ?``

> ``Intent: time``
> ``{'Question': 'when do mormons believe christ was born',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'mormons believe christ was born'}``
> ``___``
> ``Q: what does a spermologer collect ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what does a spermologer collect',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'a spermologer collect'}``
> ``___``
> ``Q: what musical instrument did prewitt play in james jones 's from here to eternity ?``

> ``Intent: describe_attribute``
> ``{'Question': "what musical instrument did prewitt play in james jones's from "``
>              ``'here to eternity',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'musical instrument',``
>  ``'thing': "prewitt play in james jones's from here to eternity"}``
> ``___``
> ``Q: does it fit pf sw2mdca ss ?``

> ``Intent: confirm``
> ``{'Question': 'does it fit pf sw2mdca ss',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'fit pf sw2mdca ss'}``
> ``___``
> ``Q: what 's the first day of the week ?``

> ``Intent: relate_attributes``
> ``{'Question': "what's the first day of the week",``
>  ``'QuestionIntent': 'relate_attributes',``
>  ``'property': 'the week',``
>  ``'thing': 's the first day'}``
> ``___``
> ``Q: what does gringo mean ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what does gringo mean',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'gringo mean'}``
> ``___``
> ``Q: who were the yankee 's frequent enemies ?``

> ``Intent: assign_entity``
> ``{'Question': "who were the yankee's frequent enemies",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': "were the yankee's frequent enemies"}``
> ``___``
> ``Q: which city did christian crusaders fight to recapture from the muslims ?``

> ``Intent: select_option``
> ``{'Question': 'which city did christian crusaders fight to recapture from the '``
>              ``'muslims',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'city did christian crusaders fight to recapture from the muslims'}``
> ``___``
> ``Q: in what year was de gaulle elected president of france ?``

> ``Intent: time``
> ``{'Question': 'in what year was de gaulle elected president of france',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'de gaulle elected president of france'}``
> ``___``
> ``Q: who was lacan ?``

> ``Intent: assign_entity``
> ``{'Question': 'who was lacan',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'was lacan'}``
> ``___``
> ``Q: where did the term `` 86ed '' come from ?``

> ``Intent: place``
> ``{'Question': "where did the term  86ed'' come from",``
>  ``'QuestionIntent': 'place',``
>  ``'thing': "the term  86ed'' come from"}``
> ``___``
> ``Q: does the old stack kit fit on the new washer and old dryer ?``

> ``Intent: confirm``
> ``{'Question': 'does the old stack kit fit on the new washer and old dryer',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'old stack kit fit on the new washer and old dryer'}``
> ``___``
> ``Q: when is bastille day ?``

> ``Intent: time``
> ``{'Question': 'when is bastille day',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'bastille day'}``
> ``___``
> ``Q: why did the world enter a global depression in 1929 ?``

> ``Intent: explanation``
> ``{'Question': 'why did the world enter a global depression in 1929',``
>  ``'QuestionIntent': 'explanation',``
>  ``'statement': 'the world enter a global depression in 1929'}``
> ``___``
> ``Q: who founded the modern theory of probability ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who founded the modern theory of probability',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'founded the modern theory',``
>  ``'thing': 'probability'}``
> ``___``
> ``Q: in what city or state do the most gay men live in ?``

> ``Intent: select_option``
> ``{'Question': 'in what city or state do the most gay men live in',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'city or state do the most gay men live in'}``
> ``___``
> ``Q: where is basque country located ?``

> ``Intent: place``
> ``{'Question': 'where is basque country located',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'basque country'}``
> ``___``
> ``Q: what time does the president give his speech ?``

> ``Intent: time``
> ``{'Question': 'what time does the president give his speech',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the president give his speech'}``
> ``___``
> ``Q: whom did lauren bacall marry after her husband humphrey bogart died ?``

> ``Intent: responsible_entity``
> ``{'Question': 'whom did lauren bacall marry after her husband humphrey bogart '``
>              ``'died',``
>  ``'QuestionIntent': 'responsible_entity',``
>  ``'thing': 'did lauren bacall marry after her husband humphrey bogart died'}``
> ``___``
> ``Q: what was the name of the first russian astronaut to do a spacewalk ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what was the name of the first russian astronaut to do a '``
>              ``'spacewalk',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the name',``
>  ``'thing': 'the first russian astronaut to do a spacewalk'}``
> ``___``
> ``Q: who played the original charlie 's angels ?``

> ``Intent: assign_entity``
> ``{'Question': "who played the original charlie's angels",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': "played the original charlie's angels"}``
> ``___``
> ``Q: who was the first king of england ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the first king of england',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the first king',``
>  ``'thing': 'england'}``
> ``___``
> ``Q: who followed caesar ?``

> ``Intent: assign_entity``
> ``{'Question': 'who followed caesar',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'followed caesar'}``
> ``___``
> ``Q: what judith rossner novel was made into a film starring diane keaton ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what judith rossner novel was made into a film starring diane '``
>              ``'keaton',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'judith rossner novel w',``
>  ``'thing': 'made into a film starring diane keaton'}``
> ``___``
> ``Q: who else was considered for the role of luke skywalker when george lucas was casting for star wars ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who else was considered for the role of luke skywalker when '``
>              ``'george lucas was casting for star wars',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'else was considered',``
>  ``'thing': 'the role of luke skywalker when george lucas was casting for star '``
>           ``'wars'}``
> ``___``
> ``Q: where is the rose bowl played ?``

> ``Intent: place``
> ``{'Question': 'where is the rose bowl played',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'the rose bowl played'}``
> ``___``
> ``Q: when was the first wall street journal published ?``

> ``Intent: time``
> ``{'Question': 'when was the first wall street journal published',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the first wall street journal published'}``
> ``___``
> ``Q: what horse did zorro ride ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what horse did zorro ride',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'horse',``
>  ``'thing': 'zorro ride'}``
> ``___``
> ``Q: who founded the unification church ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who founded the unification church',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'founded the unificati',``
>  ``'thing': 'church'}``
> ``___``
> ``Q: who earns their money the hard way ?``

> ``Intent: assign_entity``
> ``{'Question': 'who earns their money the hard way',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'earns their money the hard way'}``
> ``___``
> ``Q: what was organized as a confederate veterans ' social club in pulaski , in tennessee , in 1866 ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': "what was organized as a confederate veterans' social club in "``
>              ``'pulaski  in tennessee  in 1866',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'pulaski  in tennessee  in 1866',``
>  ``'thing': "was organized as a confederate veterans' social club"}``
> ``___``
> ``Q: what is a fear of being alone ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is a fear of being alone',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'a fear',``
>  ``'thing': 'being alone'}``
> ``___``
> ``Q: where do hyenas live ?``

> ``Intent: place``
> ``{'Question': 'where do hyenas live',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'hyenas live'}``
> ``___``
> ``Q: can it be removed ?``

> ``Intent: hability_check``
> ``{'Question': 'can it be removed',``
>  ``'QuestionIntent': 'hability_check',``
>  ``'hability': 'removed',``
>  ``'thing': 'it'}``
> ``___``
> ``Q: does the stainless steel trim get scratched by the cookware ?``

> ``Intent: confirm``
> ``{'Question': 'does the stainless steel trim get scratched by the cookware',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'stainless steel trim get scratched by the cookware'}``
> ``___``
> ``Q: what are the developmental stages of a swimmer ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what are the developmental stages of a swimmer',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the developmental stages',``
>  ``'thing': 'a swimmer'}``
> ``___``
> ``Q: whose image is alleged to be on the shroud of turin ?``

> ``Intent: responsible_entity``
> ``{'Question': 'whose image is alleged to be on the shroud of turin',``
>  ``'QuestionIntent': 'responsible_entity',``
>  ``'thing': 'image is alleged to be on the shroud of turin'}``
> ``___``
> ``Q: who made the musical plea be true to your school ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who made the musical plea be true to your school',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'made the musical plea be true',``
>  ``'thing': 'your school'}``
> ``___``
> ``Q: will this work to connect a wgd9200sq0 to a wfw9150ww00 washer ?``

> ``Intent: confirm``
> ``{'Question': 'will this work to connect a wgd9200sq0 to a wfw9150ww00 washer',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'work to connect a wgd9200sq0 to a wfw9150ww00 washer'}``
> ``___``
> ``Q: what is the nature of learning ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the nature of learning',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the nature',``
>  ``'thing': 'learning'}``
> ``___``
> ``Q: how do doctors diagnose bone cancer ?``

> ``Intent: step_by_step``
> ``{'Question': 'how do doctors diagnose bone cancer',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'doctors diagnose bone cancer'}``
> ``___``
> ``Q: what does the statue of liberty wear on her feet ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what does the statue of liberty wear on her feet',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the statue',``
>  ``'thing': 'liberty wear on her feet'}``
> ``___``
> ``Q: what are the chemicals used in glowsticks ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what are the chemicals used in glowsticks',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'glowsticks',``
>  ``'thing': 'are the chemicals used'}``
> ``___``
> ``Q: what year did jack nicklaus join the professional golfers association tour ?``

> ``Intent: time``
> ``{'Question': 'what year did jack nicklaus join the professional golfers '``
>              ``'association tour',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'jack nicklaus join the professional golfers association tour'}``
> ``___``
> ``Q: name the organization that is presided by a security council .``

> ``Intent: example``
> ``{'Question': 'name the organization that is presided by a security council .',``
>  ``'QuestionIntent': 'example',``
>  ``'thing': 'the organization that is presided by a security council'}``
> ``___``
> ``Q: what makes a tornado turn ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what makes a tornado turn',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'makes a tornado turn'}``
> ``___``
> ``Q: how many years did it take james joyce to write ulysses ?``

> ``Intent: quantity``
> ``{'Question': 'how many years did it take james joyce to write ulysses',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'years did it take james joyce to write ulysses'}``
> ``___``
> ``Q: who accompanied space ghost on his missions ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who accompanied space ghost on his missions',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'accompanied space ghost',``
>  ``'thing': 'his missions'}``
> ``___``
> ``Q: who was the first american in space ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the first american in space',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the first american',``
>  ``'thing': 'space'}``
> ``___``
> ``Q: how many oceans are there and name them ?``

> ``Intent: quantity``
> ``{'Question': 'how many oceans are there and name them',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'oceans are there and name them'}``
> ``___``
> ``Q: is this the same bulb as the euv-13b ?``

> ``Intent: confirm``
> ``{'Question': 'is this the same bulb as the euv-13b',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'the same bulb as the euv-13b'}``
> ``___``
> ``Q: how long should a person wash their hands before they are clean ?``

> ``Intent: duration``
> ``{'Question': 'how long should a person wash their hands before they are clean',``
>  ``'QuestionIntent': 'duration',``
>  ``'statement': 'should a person wash their hands before they are clean'}``
> ``___``
> ``Q: what do economists do ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what do economists do',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'economists do'}``
> ``___``
> ``Q: what does the latin ante mortem mean ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what does the latin ante mortem mean',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the latin ante mortem mean'}``
> ``___``
> ``Q: can you bake corn bread on this without it burnding. ?``

> ``Intent: hability_check``
> ``{'Question': 'can you bake corn bread on this without it burnding.',``
>  ``'QuestionIntent': 'hability_check',``
>  ``'hability': 'bake corn bread on this without it burnding'}``
> ``___``
> ``Q: does it accommodate a dishwasher ?``

> ``Intent: confirm``
> ``{'Question': 'does it accommodate a dishwasher',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'accommodate a dishwasher'}``
> ``___``
> ``Q: what u.s. state records the least rainfall ?``

> ``Intent: place``
> ``{'Question': 'what u.s. state records the least rainfall',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'records the least rainfall'}``
> ``___``
> ``Q: what diminutive american female gymnast stole the show at the 1984 olympics ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what diminutive american female gymnast stole the show at the '``
>              ``'1984 olympics',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'the 1984 olympics',``
>  ``'thing': 'diminutive american female gymnast stole the show'}``
> ``___``
> ``Q: should i program artificial stupidity?``

> ``Intent: advice``
> ``{'Question': 'should i program artificial stupidity',``
>  ``'QuestionIntent': 'advice',``
>  ``'action': 'program artificial stupidity'}``
> ``___``
> ``Q: who leads the star ship enterprise in star trek ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who leads the star ship enterprise in star trek',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'leads the star ship enterprise',``
>  ``'thing': 'star trek'}``
> ``___``
> ``Q: who won a pulitzer prize for his novel the caine mutiny ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who won a pulitzer prize for his novel the caine mutiny',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'w',``
>  ``'thing': 'a pulitzer prize for his novel the caine mutiny'}``
> ``___``
> ``Q: who was international olympic committee chairman at the 1936 summer games ?``

> ``Intent: assign_entity``
> ``{'Question': 'who was international olympic committee chairman at the 1936 '``
>              ``'summer games',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'was international olympic committee chairman at the 1936 summer '``
>               ``'games'}``
> ``___``
> ``Q: who was jane goodall ?``

> ``Intent: assign_entity``
> ``{'Question': 'who was jane goodall',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'was jane goodall'}``
> ``___``
> ``Q: where did the myth of santa claus originate ?``

> ``Intent: place``
> ``{'Question': 'where did the myth of santa claus originate',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'the myth of santa claus originate'}``
> ``___``
> ``Q: what does the six-footed musca domestica become when it enters a house ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what does the six-footed musca domestica become when it enters a '``
>              ``'house',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the six-footed musca domestica become when it enters a house'}``
> ``___``
> ``Q: what is the aim-54c phoenix ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is the aim-54c phoenix',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the aim-54c phoenix'}``
> ``___``
> ``Q: who is barbara jordan ?``

> ``Intent: assign_entity``
> ``{'Question': 'who is barbara jordan',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'is barbara jordan'}``
> ``___``
> ``Q: can it be settled on a bathtub ?``

> ``Intent: hability_check``
> ``{'Question': 'can it be settled on a bathtub',``
>  ``'QuestionIntent': 'hability_check',``
>  ``'hability': 'settled on a bathtub',``
>  ``'thing': 'it'}``
> ``___``
> ``Q: who made the first gas engine ?``

> ``Intent: assign_entity``
> ``{'Question': 'who made the first gas engine',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'made the first gas engine'}``
> ``___``
> ``Q: how do i find the balance of my social security account ?``

> ``Intent: step_by_step``
> ``{'Question': 'how do i find the balance of my social security account',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'find balance my social security account'}``
> ``___``
> ``Q: what is the longest english word ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is the longest english word',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the longest english word'}``
> ``___``
> ``Q: how can i transport files from one computer to another ?``

> ``Intent: step_by_step``
> ``{'Question': 'how can i transport files from one computer to another',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'transport files from one computer another'}``
> ``___``
> ``Q: what are the different approaches of systems analysis ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what are the different approaches of systems analysis',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the different approaches',``
>  ``'thing': 'systems analysis'}``
> ``___``
> ``Q: why did the chicken cross the road ?``

> ``Intent: explanation``
> ``{'Question': 'why did the chicken cross the road',``
>  ``'QuestionIntent': 'explanation',``
>  ``'statement': 'the chicken cross the road'}``
> ``___``
> ``Q: when was florida admitted into the union ?``

> ``Intent: time``
> ``{'Question': 'when was florida admitted into the union',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'florida admitted into the union'}``
> ``___``
> ``Q: what 's approaching when a cyclist shouts : `` oil '' ?``

> ``Intent: retrieve_information``
> ``{'Question': "what's approaching when a cyclist shouts :  oil''",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 's approaching when a cyclist shouts :  oil'}``
> ``___``
> ``Q: who is known as `` the world 's oldest teenager '' ?``

> ``Intent: assign_entity``
> ``{'Question': "who is known as  the world's oldest teenager''",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': "is known as  the world's oldest teenager"}``
> ``___``
> ``Q: would this pick up pine needles on a lawn ?``

> ``Intent: confirm``
> ``{'Question': 'would this pick up pine needles on a lawn',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'pick up pine needles on a lawn'}``
> ``___``
> ``Q: what is a ball that hits the foul pole called ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what is a ball that hits the foul pole called',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'hits the foul pole called',``
>  ``'thing': 'is a ball th'}``
> ``___``
> ``Q: which company created the internet browser mosaic ?``

> ``Intent: select_option``
> ``{'Question': 'which company created the internet browser mosaic',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'company created the internet browser mosaic'}``
> ``___``
> ``Q: who were the five marx brothers ?``

> ``Intent: assign_entity``
> ``{'Question': 'who were the five marx brothers',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'were the five marx brothers'}``
> ``___``
> ``Q: what is the classic definition of tragic hero ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the classic definition of tragic hero',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the classic definition',``
>  ``'thing': 'tragic hero'}``
> ``___``
> ``Q: when did aldous huxley write , `` brave new world '' ?``

> ``Intent: time``
> ``{'Question': "when did aldous huxley write   brave new world''",``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'aldous huxley write   brave new world'}``
> ``___``
> ``Q: how many points make up a perfect fivepin bowling score ?``

> ``Intent: quantity``
> ``{'Question': 'how many points make up a perfect fivepin bowling score',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'points make up a perfect fivepin bowling score'}``
> ``___``
> ``Q: what is the abbreviation of the company name ` general motors ' ?``

> ``Intent: describe_attribute``
> ``{'Question': "what is the abbreviation of the company name  general motors'",``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the abbreviation',``
>  ``'thing': 'the company name  general motors'}``
> ``___``
> ``Q: what was known as the spice island ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what was known as the spice island',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'known as the spice island'}``
> ``___``
> ``Q: will the ltf lint dryer kit work on a gas dryer ?``

> ``Intent: confirm``
> ``{'Question': 'will the ltf lint dryer kit work on a gas dryer',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'ltf lint dryer kit work on a gas dryer'}``
> ``___``
> ``Q: who has the only speaking role in `` silent movie '' ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who has the only speaking role in  silent movie''",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'has the only speaking role',``
>  ``'thing': 'silent movie'}``
> ``___``
> ``Q: who is the mathematician that won the noble prize for literature in 1950 ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is the mathematician that won the noble prize for literature '``
>              ``'in 1950',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is the mathematician that w',``
>  ``'thing': 'the noble prize for literature in 1950'}``
> ``___``
> ``Q: what is the difference between neoclassical art and romanticism art ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is the difference between neoclassical art and romanticism '``
>              ``'art',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the difference between neoclassical art and romanticism art'}``
> ``___``
> ``Q: is this considered a "fill hose" ?``

> ``Intent: confirm``
> ``{'Question': 'is this considered a "fill hose"',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'considered a "fill hose'}``
> ``___``
> ``Q: what does nasdaq stand for ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what does nasdaq stand for',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'nasdaq stand for'}``
> ``___``
> ``Q: how many vietnamese were there in the soviet union ?``

> ``Intent: quantity``
> ``{'Question': 'how many vietnamese were there in the soviet union',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'vietnamese were there in the soviet union'}``
> ``___``
> ``Q: does it fit vicks v3900 humidifier ?``

> ``Intent: confirm``
> ``{'Question': 'does it fit vicks v3900 humidifier',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'fit vicks v3900 humidifier'}``
> ``___``
> ``Q: what chapter of the bible has the most verses ?``

> ``Intent: select_option``
> ``{'Question': 'what chapter of the bible has the most verses',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'chapter of the bible',``
>  ``'property': 'the most verses'}``
> ``___``
> ``Q: who are the two sons of ozzie and harriet nelson ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who are the two sons of ozzie and harriet nelson',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'are the two sons',``
>  ``'thing': 'ozzie and harriet nelson'}``
> ``___``
> ``Q: how many years do fossils take to form ?``

> ``Intent: quantity``
> ``{'Question': 'how many years do fossils take to form',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'years do fossils take to form'}``
> ``___``
> ``Q: what are the seven virtues ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what are the seven virtues',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the seven virtues'}``
> ``___``
> ``Q: what is a fear of shadows ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is a fear of shadows',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'a fear',``
>  ``'thing': 'shadows'}``
> ``___``
> ``Q: who is the greek god of the sea ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is the greek god of the sea',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is the greek god',``
>  ``'thing': 'the sea'}``
> ``___``
> ``Q: who does the advertizing for frito-lay ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who does the advertizing for frito-lay',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'does the advertizing',``
>  ``'thing': 'frito-lay'}``
> ``___``
> ``Q: what infectious disease is the world 's deadliest ?``

> ``Intent: select_option``
> ``{'Question': "what infectious disease is the world's deadliest",``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'infectious disease',``
>  ``'property': "the world's deadliest"}``
> ``___``
> ``Q: what is the full name of the plo ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the full name of the plo',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the full name',``
>  ``'thing': 'the plo'}``
> ``___``
> ``Q: why do n't you guys have some sort of contest where you ask a question and whoever finds the answers wins a prize ?``

> ``Intent: explanation``
> ``{'Question': "why do n't you guys have some sort of contest where you ask a "``
>              ``'question and whoever finds the answers wins a prize',``
>  ``'QuestionIntent': 'explanation',``
>  ``'statement': "n't you guys have some sort of contest where you ask a question "``
>               ``'and whoever finds the answers wins a prize'}``
> ``___``
> ``Q: who invented silly putty ?``

> ``Intent: assign_entity``
> ``{'Question': 'who invented silly putty',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'invented silly putty'}``
> ``___``
> ``Q: who is peter weir ?``

> ``Intent: assign_entity``
> ``{'Question': 'who is peter weir',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'is peter weir'}``
> ``___``
> ``Q: when was the first steel mill in the united states built ?``

> ``Intent: time``
> ``{'Question': 'when was the first steel mill in the united states built',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the first steel mill in the united states built'}``
> ``___``
> ``Q: how do i tie dye clothes ?``

> ``Intent: step_by_step``
> ``{'Question': 'how do i tie dye clothes',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'tie dye clothes'}``
> ``___``
> ``Q: what year did the vietnam war end ?``

> ``Intent: time``
> ``{'Question': 'what year did the vietnam war end',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the vietnam war end'}``
> ``___``
> ``Q: what is `` dew point '' ?``

> ``Intent: retrieve_information``
> ``{'Question': "what is  dew point''",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'dew point'}``
> ``___``
> ``Q: what are the names of richard nixon 's two daughters ?``

> ``Intent: describe_attribute``
> ``{'Question': "what are the names of richard nixon's two daughters",``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the names',``
>  ``'thing': "richard nixon's two daughters"}``
> ``___``
> ``Q: what does the name billie mean ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what does the name billie mean',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the name billie mean'}``
> ``___``
> ``Q: how many hands does bjorn borg use when hitting his forehand ?``

> ``Intent: quantity``
> ``{'Question': 'how many hands does bjorn borg use when hitting his forehand',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'hands does bjorn borg use when hitting his forehand'}``
> ``___``
> ``Q: what city is logan airport in ?``

> ``Intent: place``
> ``{'Question': 'what city is logan airport in',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'logan airport in'}``
> ``___``
> ``Q: what is `` snoogans '' ?``

> ``Intent: retrieve_information``
> ``{'Question': "what is  snoogans''",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'snoogans'}``
> ``___``
> ``Q: who did arthur h. bremer try to assassinate on may 15 , 1972 ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who did arthur h. bremer try to assassinate on may 15  1972',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'did arthur h. bremer try',``
>  ``'thing': 'assassinate on may 15  1972'}``
> ``___``
> ``Q: how long does it take for your blood to make one complete trip through the body ?``

> ``Intent: duration``
> ``{'Question': 'how long does it take for your blood to make one complete trip '``
>              ``'through the body',``
>  ``'QuestionIntent': 'duration',``
>  ``'statement': 'does it take for your blood to make one complete trip through '``
>               ``'the body'}``
> ``___``
> ``Q: what are the four elements ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what are the four elements',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the four elements'}``
> ``___``
> ``Q: what president-to-be was the first member of congress to enlist following the attack on pearl harbor ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what president-to-be was the first member of congress to enlist '``
>              ``'following the attack on pearl harbor',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'pearl harbor',``
>  ``'thing': 'president-to-be was the first member of congress to enlist '``
>           ``'following the attack'}``
> ``___``
> ``Q: who is the director of intergovernmental affairs for the san diego county ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is the director of intergovernmental affairs for the san '``
>              ``'diego county',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is the director',``
>  ``'thing': 'intergovernmental affairs for the san diego county'}``
> ``___``
> ``Q: what mountain range is traversed by the highest railroad in the world ?``

> ``Intent: select_option``
> ``{'Question': 'what mountain range is traversed by the highest railroad in the '``
>              ``'world',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'mountain range',``
>  ``'property': 'traversed by the highest railroad in the world'}``
> ``___``
> ``Q: name the ranger who was always after yogi bear . ?``

> ``Intent: example``
> ``{'Question': 'name the ranger who was always after yogi bear .',``
>  ``'QuestionIntent': 'example',``
>  ``'thing': 'the ranger who was always after yogi bear'}``
> ``___``
> ``Q: why is black the color of mourning in the west ?``

> ``Intent: explanation``
> ``{'Question': 'why is black the color of mourning in the west',``
>  ``'QuestionIntent': 'explanation',``
>  ``'statement': 'black the color of mourning in the west'}``
> ``___``
> ``Q: where was lincoln assassinated ?``

> ``Intent: place``
> ``{'Question': 'where was lincoln assassinated',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'lincoln assassinated'}``
> ``___``
> ``Q: how do i get another city 's newspaper ?``

> ``Intent: step_by_step``
> ``{'Question': "how do i get another city's newspaper",``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': "get another city's newspaper"}``
> ``___``
> ``Q: who sued the dannon yougurt company for using a character named ron raider for promotion ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who sued the dannon yougurt company for using a character named '``
>              ``'ron raider for promotion',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'sued the dann',``
>  ``'thing': 'yougurt company for using a character named ron raider for '``
>           ``'promotion'}``
> ``___``
> ``Q: whose autobiography is titled yes i can ?``

> ``Intent: responsible_entity``
> ``{'Question': 'whose autobiography is titled yes i can',``
>  ``'QuestionIntent': 'responsible_entity',``
>  ``'thing': 'autobiography is titled yes i can'}``
> ``___``
> ``Q: what are the living conditions in cuba ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what are the living conditions in cuba',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'cuba',``
>  ``'thing': 'are the living conditions'}``
> ``___``
> ``Q: what animal has killed the most people ?``

> ``Intent: select_option``
> ``{'Question': 'what animal has killed the most people',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'animal',``
>  ``'property': 'killed the most people'}``
> ``___``
> ``Q: who developed potlatch ?``

> ``Intent: assign_entity``
> ``{'Question': 'who developed potlatch',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'developed potlatch'}``
> ``___``
> ``Q: what is a wop ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is a wop',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'a wop'}``
> ``___``
> ``Q: what is the origin of the word `` attic '' ?``

> ``Intent: describe_attribute``
> ``{'Question': "what is the origin of the word  attic''",``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the origin',``
>  ``'thing': 'the word  attic'}``
> ``___``
> ``Q: who was the 16th president of the united states ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the 16th president of the united states',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the 16th president',``
>  ``'thing': 'the united states'}``
> ``___``
> ``Q: name the various costumed personas of dr. henry pym .``

> ``Intent: example``
> ``{'Question': 'name the various costumed personas of dr. henry pym .',``
>  ``'QuestionIntent': 'example',``
>  ``'thing': 'the various costumed personas of dr. henry pym'}``
> ``___``
> ``Q: who won the first world series ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who won the first world series',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'w',``
>  ``'thing': 'the first world series'}``
> ``___``
> ``Q: what is black hills , south dakota most famous for ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is black hills  south dakota most famous for',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'black hills  south dakota most famous for'}``
> ``___``
> ``Q: whose acceptance speech of more than 3 minutes prompted a time limit on academy award thank-yous ?``

> ``Intent: responsible_entity``
> ``{'Question': 'whose acceptance speech of more than 3 minutes prompted a time '``
>              ``'limit on academy award thank-yous',``
>  ``'QuestionIntent': 'responsible_entity',``
>  ``'thing': 'acceptance speech of more than 3 minutes prompted a time limit on '``
>           ``'academy award thank-yous'}``
> ``___``
> ``Q: what 's the word for broken glass or sharp rocks embedded in cement on top of a wall ?``

> ``Intent: describe_attribute``
> ``{'Question': "what's the word for broken glass or sharp rocks embedded in "``
>              ``'cement on top of a wall',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 's the word',``
>  ``'thing': 'broken glass or sharp rocks embedded in cement on top of a wall'}``
> ``___``
> ``Q: who was quetzalcoatl ?``

> ``Intent: assign_entity``
> ``{'Question': 'who was quetzalcoatl',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'was quetzalcoatl'}``
> ``___``
> ``Q: who was the conservationist who served as spokesperson for post grape nuts ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the conservationist who served as spokesperson for post '``
>              ``'grape nuts',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the conservationist',``
>  ``'thing': 'served as spokesperson for post grape nuts'}``
> ``___``
> ``Q: what was the chivington massacre ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what was the chivington massacre',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the chivington massacre'}``
> ``___``
> ``Q: what explorer was nicknamed iberia 's pilot ?``

> ``Intent: describe_attribute``
> ``{'Question': "what explorer was nicknamed iberia's pilot",``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'explorer w',``
>  ``'thing': "nicknamed iberia's pilot"}``
> ``___``
> ``Q: who holds the nfl record for most touchdowns in a season ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who holds the nfl record for most touchdowns in a season',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'holds the nfl record',``
>  ``'thing': 'most touchdowns in a season'}``
> ``___``
> ``Q: how is it correct to say ` qigong ' ?``

> ``Intent: step_by_step``
> ``{'Question': "how is it correct to say  qigong'",``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'it correct say qigong'}``
> ``___``
> ``Q: what is a transistor ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is a transistor',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'a transistor'}``
> ``___``
> ``Q: what is prepared mustard ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is prepared mustard',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'prepared mustard'}``
> ``___``
> ``Q: who turned all he touched to gold ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who turned all he touched to gold',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'turned all he touched',``
>  ``'thing': 'gold'}``
> ``___``
> ``Q: who banned peter rose from baseball for betting on games ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who banned peter rose from baseball for betting on games',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'banned peter rose from baseball',``
>  ``'thing': 'betting on games'}``
> ``___``
> ``Q: what does a chairbound basophobic fear ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what does a chairbound basophobic fear',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'a chairbound basophobic fear'}``
> ``___``
> ``Q: how do i make fuel bricks from recycled newspaper ?``

> ``Intent: step_by_step``
> ``{'Question': 'how do i make fuel bricks from recycled newspaper',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'make fuel bricks from recycled newspaper'}``
> ``___``
> ``Q: what 's the tallest building in new york city ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': "what's the tallest building in new york city",``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'new york city',``
>  ``'thing': 's the tallest building'}``
> ``___``
> ``Q: what are the most common breeding birds in the u.s. ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what are the most common breeding birds in the u.s.',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the most common breeding birds in the u.s'}``
> ``___``
> ``Q: what is the rarest coin ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is the rarest coin',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the rarest coin'}``
> ``___``
> ``Q: how many people in the world speak french ?``

> ``Intent: quantity``
> ``{'Question': 'how many people in the world speak french',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'people in the world speak french'}``
> ``___``
> ``Q: who thought he 'd never see a poem lovely as a tree ?``

> ``Intent: assign_entity``
> ``{'Question': "who thought he'd never see a poem lovely as a tree",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': "thought he'd never see a poem lovely as a tree"}``
> ``___``
> ``Q: where is logan airport ?``

> ``Intent: place``
> ``{'Question': 'where is logan airport',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'logan airport'}``
> ``___``
> ``Q: what are shooting stars ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what are shooting stars',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'shooting stars'}``
> ``___``
> ``Q: who wrote the look of love after viewing ursula andress ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who wrote the look of love after viewing ursula andress',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'wrote the look',``
>  ``'thing': 'love after viewing ursula andress'}``
> ``___``
> ``Q: when did mount st. helens last erupt ?``

> ``Intent: time``
> ``{'Question': 'when did mount st. helens last erupt',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'mount st. helens last erupt'}``
> ``___``
> ``Q: who sang the song `` hooked on a feeling '' in the dancing baby episode of `` ally mcbeal '' ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who sang the song  hooked on a feeling'' in the dancing baby "``
>              ``"episode of  ally mcbeal''",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'sang the song  hooked',``
>  ``'thing': "a feeling'' in the dancing baby episode of  ally mcbeal"}``
> ``___``
> ``Q: what does sids stand for ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what does sids stand for',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'sids stand for'}``
> ``___``
> ``Q: what year did the united states pass the copyright law ?``

> ``Intent: time``
> ``{'Question': 'what year did the united states pass the copyright law',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the united states pass the copyright law'}``
> ``___``
> ``Q: what does `` antidisestablishmentarianism '' mean ?``

> ``Intent: retrieve_information``
> ``{'Question': "what does  antidisestablishmentarianism'' mean",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': "antidisestablishmentarianism'' mean"}``
> ``___``
> ``Q: what is the abbreviated expression for the national bureau of investigation ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the abbreviated expression for the national bureau of '``
>              ``'investigation',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the abbreviated expression for the national bureau',``
>  ``'thing': 'investigation'}``
> ``___``
> ``Q: who invented the road traffic cone ?``

> ``Intent: assign_entity``
> ``{'Question': 'who invented the road traffic cone',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'invented the road traffic cone'}``
> ``___``
> ``Q: what are the greek numerals ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what are the greek numerals',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the greek numerals'}``
> ``___``
> ``Q: how far can a man travel in outer space ?``

> ``Intent: distance``
> ``{'Question': 'how far can a man travel in outer space',``
>  ``'QuestionIntent': 'distance',``
>  ``'location': 'can a man travel in outer space'}``
> ``___``
> ``Q: who appointed the chair of the federal reserve ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who appointed the chair of the federal reserve',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'appointed the chair',``
>  ``'thing': 'the federal reserve'}``
> ``___``
> ``Q: what is the 401 , k , plan ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is the 401  k  plan',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the 401  k  plan'}``
> ``___``
> ``Q: what then-derogatory term was applied to the painters monet , sisley , pissarro , renoir and degas ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what then-derogatory term was applied to the painters monet  '``
>              ``'sisley  pissarro  renoir and degas',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'then-derogatory term w',``
>  ``'thing': 'applied to the painters monet  sisley  pissarro  renoir and degas'}``
> ``___``
> ``Q: what 's the colored part of the eye called ?``

> ``Intent: relate_attributes``
> ``{'Question': "what's the colored part of the eye called",``
>  ``'QuestionIntent': 'relate_attributes',``
>  ``'property': 'the eye called',``
>  ``'thing': 's the colored part'}``
> ``___``
> ``Q: what time are you thinking of going to the dentist ?``

> ``Intent: time``
> ``{'Question': 'what time are you thinking of going to the dentist',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'you thinking of going to the dentist'}``
> ``___``
> ``Q: does this filter fit the holmes hm5100 ?``

> ``Intent: confirm``
> ``{'Question': 'does this filter fit the holmes hm5100',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'filter fit the holmes hm5100'}``
> ``___``
> ``Q: what golfer has been called ohio fats and blobbo ?``

> ``Intent: select_option``
> ``{'Question': 'what golfer has been called ohio fats and blobbo',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'golfer',``
>  ``'property': 'been called ohio fats and blobbo'}``
> ``___``
> ``Q: are you ill ?``

> ``Intent: query_action``
> ``{'Question': 'are you ill', 'QuestionIntent': 'query_action', 'action': 'ill'}``
> ``___``
> ``Q: will this work on astro turf to pick up small bugs and leaves ?``

> ``Intent: confirm``
> ``{'Question': 'will this work on astro turf to pick up small bugs and leaves',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'work on astro turf to pick up small bugs and leaves'}``
> ``___``
> ``Q: what caused the lynmouth floods ?``

> ``Intent: causal_attribute``
> ``{'Question': 'what caused the lynmouth floods',``
>  ``'QuestionIntent': 'causal_attribute',``
>  ``'effect': 'the lynmouth floods'}``
> ``___``
> ``Q: who is johnny carson ?``

> ``Intent: assign_entity``
> ``{'Question': 'who is johnny carson',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'is johnny carson'}``
> ``___``
> ``Q: what other name were the `` little rascals '' known as ?``

> ``Intent: describe_attribute``
> ``{'Question': "what other name were the  little rascals'' known as",``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'other name',``
>  ``'thing': "the  little rascals'' known as"}``
> ``___``
> ``Q: how do fuel injectors work ?``

> ``Intent: step_by_step``
> ``{'Question': 'how do fuel injectors work',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'fuel injectors work'}``
> ``___``
> ``Q: how fast is light ?``

> ``Intent: describe_attribute``
> ``{'Question': 'how fast is light',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'fast',``
>  ``'thing': 'light'}``
> ``___``
> ``Q: how many species of sharks are there ?``

> ``Intent: quantity``
> ``{'Question': 'how many species of sharks are there',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'species of sharks are there'}``
> ``___``
> ``Q: who sent the brief message `` i came , i saw , i conquered '' ?``

> ``Intent: assign_entity``
> ``{'Question': "who sent the brief message  i came  i saw  i conquered''",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'sent the brief message  i came  i saw  i conquered'}``
> ``___``
> ``Q: who was shakespeare 's moorish general ?``

> ``Intent: assign_entity``
> ``{'Question': "who was shakespeare's moorish general",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': "was shakespeare's moorish general"}``
> ``___``
> ``Q: which of the following was rhodes scholar ?``

> ``Intent: select_option``
> ``{'Question': 'which of the following was rhodes scholar',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'of the following was rhodes scholar'}``
> ``___``
> ``Q: what part of your body contains the corpus callosum ?``

> ``Intent: relate_attributes``
> ``{'Question': 'what part of your body contains the corpus callosum',``
>  ``'QuestionIntent': 'relate_attributes',``
>  ``'property': 'your body contains the corpus callosum',``
>  ``'thing': 'part'}``
> ``___``
> ``Q: where do chihuahuas come from ?``

> ``Intent: place``
> ``{'Question': 'where do chihuahuas come from',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'chihuahuas come from'}``
> ``___``
> ``Q: why are the ears your center of balance ?``

> ``Intent: explanation``
> ``{'Question': 'why are the ears your center of balance',``
>  ``'QuestionIntent': 'explanation',``
>  ``'statement': 'the ears your center of balance'}``
> ``___``
> ``Q: who is langston hughes ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is langston hughes',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is langst',``
>  ``'thing': 'hughes'}``
> ``___``
> ``Q: who killed lee harvey oswald ?``

> ``Intent: assign_entity``
> ``{'Question': 'who killed lee harvey oswald',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'killed lee harvey oswald'}``
> ``___``
> ``Q: what u.s. state has an element named for it ?``

> ``Intent: place``
> ``{'Question': 'what u.s. state has an element named for it',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'has an element named for it'}``
> ``___``
> ``Q: what household facility contains a float ball , ballcock , and overflow tube ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what household facility contains a float ball  ballcock  and '``
>              ``'overflow tube',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'ball  ballcock  and overflow tube',``
>  ``'thing': 'household facility contains a flo'}``
> ``___``
> ``Q: what asian leader was known as the little brown saint ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what asian leader was known as the little brown saint',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'asian leader w',``
>  ``'thing': 'known as the little brown saint'}``
> ``___``
> ``Q: what caused harry houdini 's death ?``

> ``Intent: causal_attribute``
> ``{'Question': "what caused harry houdini's death",``
>  ``'QuestionIntent': 'causal_attribute',``
>  ``'effect': "harry houdini's death"}``
> ``___``
> ``Q: how many years ago did the ship titanic sink ?``

> ``Intent: quantity``
> ``{'Question': 'how many years ago did the ship titanic sink',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'years ago did the ship titanic sink'}``
> ``___``
> ``Q: what movie did madilyn kahn star in with gene wilder ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what movie did madilyn kahn star in with gene wilder',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'movie',``
>  ``'thing': 'madilyn kahn star in with gene wilder'}``
> ``___``
> ``Q: can i install on wall ?``

> ``Intent: confirm``
> ``{'Question': 'can i install on wall',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'install on wall'}``
> ``___``
> ``Q: how to kill animals ( a cow ) and make meat?``

> ``Intent: step_by_step``
> ``{'Question': 'how to kill animals ( a cow ) and make meat',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'kill animals ( cow ) and make meat'}``
> ``___``
> ``Q: what cocktail inspired john doxat to write the book stirred-not shaken ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what cocktail inspired john doxat to write the book stirred-not '``
>              ``'shaken',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'to write the book stirred-not shaken',``
>  ``'thing': 'cocktail inspired john dox'}``
> ``___``
> ``Q: what are the benelux countries ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what are the benelux countries',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the benelux countries'}``
> ``___``
> ``Q: whose cover is that of an employee of universal import and export ?``

> ``Intent: responsible_entity``
> ``{'Question': 'whose cover is that of an employee of universal import and '``
>              ``'export',``
>  ``'QuestionIntent': 'responsible_entity',``
>  ``'thing': 'cover is that of an employee of universal import and export'}``
> ``___``
> ``Q: is there a connection for the dish washer ?``

> ``Intent: confirm``
> ``{'Question': 'is there a connection for the dish washer',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'a connection for the dish washer'}``
> ``___``
> ``Q: who wrote ` dubliners ' ?``

> ``Intent: assign_entity``
> ``{'Question': "who wrote  dubliners'",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'wrote  dubliners'}``
> ``___``
> ``Q: where was christopher columbus born ?``

> ``Intent: place``
> ``{'Question': 'where was christopher columbus born',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'christopher columbus born'}``
> ``___``
> ``Q: what state in the u.s. has the most blacks ?``

> ``Intent: select_option``
> ``{'Question': 'what state in the u.s. has the most blacks',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'state in the u.s',``
>  ``'property': 'the most blacks'}``
> ``___``
> ``Q: will these range replacement knobs fit a tappan electric stove ?``

> ``Intent: confirm``
> ``{'Question': 'will these range replacement knobs fit a tappan electric stove',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'range replacement knobs fit a tappan electric stove'}``
> ``___``
> ``Q: who wrote the farmer 's almanac ?``

> ``Intent: assign_entity``
> ``{'Question': "who wrote the farmer's almanac",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': "wrote the farmer's almanac"}``
> ``___``
> ``Q: what novel inspired the movie bladerunner ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what novel inspired the movie bladerunner',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'novel inspired the movie bladerunner'}``
> ``___``
> ``Q: when was cnn 's first broadcast ?``

> ``Intent: time``
> ``{'Question': "when was cnn's first broadcast",``
>  ``'QuestionIntent': 'time',``
>  ``'thing': "cnn's first broadcast"}``
> ``___``
> ``Q: name the disposable razor that `` costs about 19 cents . ''``

> ``Intent: example``
> ``{'Question': "name the disposable razor that  costs about 19 cents .''",``
>  ``'QuestionIntent': 'example',``
>  ``'thing': 'the disposable razor that  costs about 19 cents'}``
> ``___``
> ``Q: on what t.v. show could tom terrific be found ?``

> ``Intent: unknown``
> ``{'Question': 'on what t.v. show could tom terrific be found',``
>  ``'QuestionIntent': 'unknown'}``
> ``___``
> ``Q: name a golf course in myrtle beach .``

> ``Intent: example``
> ``{'Question': 'name a golf course in myrtle beach .',``
>  ``'QuestionIntent': 'example',``
>  ``'thing': 'a golf course in myrtle beach'}``
> ``___``
> ``Q: how many species of the great white shark are there ?``

> ``Intent: quantity``
> ``{'Question': 'how many species of the great white shark are there',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'species of the great white shark are there'}``
> ``___``
> ``Q: does this have a cello tuner setting ?``

> ``Intent: confirm``
> ``{'Question': 'does this have a cello tuner setting',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'have a cello tuner setting'}``
> ``___``
> ``Q: what is paracetamol ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is paracetamol',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'paracetamol'}``
> ``___``
> ``Q: who said , `` i shall return . '' during world war two ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who said   i shall return .'' during world war two",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'said   i shall return',``
>  ``'thing': 'world war two'}``
> ``___``
> ``Q: who created the character of scrooge ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who created the character of scrooge',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'created the character',``
>  ``'thing': 'scrooge'}``
> ``___``
> ``Q: cnn began broadcasting in what year ?``

> ``Intent: unknown``
> ``{'Question': 'cnn began broadcasting in what year', 'QuestionIntent': 'unknown'}``
> ``___``
> ``Q: does this monitor read humidity levels below 16% ?``

> ``Intent: confirm``
> ``{'Question': 'does this monitor read humidity levels below 16%',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'monitor read humidity levels below 16'}``
> ``___``
> ``Q: what is titanium ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is titanium',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'titanium'}``
> ``___``
> ``Q: when did muhammad live ?``

> ``Intent: time``
> ``{'Question': 'when did muhammad live',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'muhammad live'}``
> ``___``
> ``Q: what 's the name of the temple that is located near the capital city of laos ?``

> ``Intent: select_option``
> ``{'Question': "what's the name of the temple that is located near the capital "``
>              ``'city of laos',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 's the name of the temple that',``
>  ``'property': 'located near the capital city of laos'}``
> ``___``
> ``Q: who wrote unsafe at any speed ?``

> ``Intent: assign_entity``
> ``{'Question': 'who wrote unsafe at any speed',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'wrote unsafe at any speed'}``
> ``___``
> ``Q: what is the fastest commercial automobile that can be bought in the us ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the fastest commercial automobile that can be bought in '``
>              ``'the us',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'is the fastest commercial automobile that can be bought',``
>  ``'thing': 'the us'}``
> ``___``
> ``Q: how many feet are there in a fathom ?``

> ``Intent: quantity``
> ``{'Question': 'how many feet are there in a fathom',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'feet are there in a fathom'}``
> ``___``
> ``Q: who are the challengers of the unknown ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who are the challengers of the unknown',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'are the challengers',``
>  ``'thing': 'the unknown'}``
> ``___``
> ``Q: who advised listeners to `` see the u.s.a. in your chevrolet '' ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who advised listeners to  see the u.s.a. in your chevrolet''",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'advised listeners',``
>  ``'thing': 'see the u.s.a. in your chevrolet'}``
> ``___``
> ``Q: how did the tradition of best man start ?``

> ``Intent: explanation``
> ``{'Question': 'how did the tradition of best man start',``
>  ``'QuestionIntent': 'explanation',``
>  ``'statement': 'the tradition of best man start'}``
> ``___``
> ``Q: when was berlin 's brandenburg gate erected ?``

> ``Intent: time``
> ``{'Question': "when was berlin's brandenburg gate erected",``
>  ``'QuestionIntent': 'time',``
>  ``'thing': "berlin's brandenburg gate erected"}``
> ``___``
> ``Q: who 's the king of swing ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who's the king of swing",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 's the king',``
>  ``'thing': 'swing'}``
> ``___``
> ``Q: how much money does a back injury lawsuit get ?``

> ``Intent: quantity``
> ``{'Question': 'how much money does a back injury lawsuit get',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'money does a back injury lawsuit get'}``
> ``___``
> ``Q: who made the first surfboard ?``

> ``Intent: assign_entity``
> ``{'Question': 'who made the first surfboard',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'made the first surfboard'}``
> ``___``
> ``Q: which hair care product told us `` hate that gray , wash it away '' ?``

> ``Intent: select_option``
> ``{'Question': "which hair care product told us  hate that gray  wash it away''",``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'hair care product told us  hate that gray  wash it away'}``
> ``___``
> ``Q: could i pay 1 shipping price if you bundle it ?``

> ``Intent: confirm``
> ``{'Question': 'could i pay 1 shipping price if you bundle it',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'pay 1 shipping price if you bundle it'}``
> ``___``
> ``Q: who provides telephone service in orange county , california ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who provides telephone service in orange county  california',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'provides telephone service',``
>  ``'thing': 'orange county  california'}``
> ``___``
> ``Q: who is desmond tutu ?``

> ``Intent: assign_entity``
> ``{'Question': 'who is desmond tutu',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'is desmond tutu'}``
> ``___``
> ``Q: will it fit a 10 ft. ceiling?``

> ``Intent: confirm``
> ``{'Question': 'will it fit a 10 ft. ceiling',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'fit a 10 ft. ceiling'}``
> ``___``
> ``Q: what are maid-rites ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what are maid-rites',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'maid-rites'}``
> ``___``
> ``Q: how many bends are there in a standard paper clip ?``

> ``Intent: quantity``
> ``{'Question': 'how many bends are there in a standard paper clip',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'bends are there in a standard paper clip'}``
> ``___``
> ``Q: what italian liner was hijacked in 1985 ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what italian liner was hijacked in 1985',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': '1985',``
>  ``'thing': 'italian liner was hijacked'}``
> ``___``
> ``Q: what weapon is the mythological character apollo most proficient with ?``

> ``Intent: select_option``
> ``{'Question': 'what weapon is the mythological character apollo most proficient '``
>              ``'with',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'weapon',``
>  ``'property': 'the mythological character apollo most proficient with'}``
> ``___``
> ``Q: what is the speed of light?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the speed of light',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the speed',``
>  ``'thing': 'light'}``
> ``___``
> ``Q: what are the different types of plastic ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what are the different types of plastic',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the different types',``
>  ``'thing': 'plastic'}``
> ``___``
> ``Q: what country 's people are the top television watchers ?``

> ``Intent: place``
> ``{'Question': "what country's people are the top television watchers",``
>  ``'QuestionIntent': 'place',``
>  ``'property': 'the top television watchers',``
>  ``'thing': 's people'}``
> ``___``
> ``Q: what city houses the u.s. headquarters of procter and gamble ?``

> ``Intent: place``
> ``{'Question': 'what city houses the u.s. headquarters of procter and gamble',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'houses the u.s. headquarters of procter and gamble'}``
> ``___``
> ``Q: who played the part of the godfather in the movie , ` the godfather ' ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who played the part of the godfather in the movie   the '``
>              ``"godfather'",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'played the part',``
>  ``'thing': 'the godfather in the movie   the godfather'}``
> ``___``
> ``Q: who directed the wild bunch ?``

> ``Intent: assign_entity``
> ``{'Question': 'who directed the wild bunch',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'directed the wild bunch'}``
> ``___``
> ``Q: what sign is the water carrier the zodiacal symbol for ?``

> ``Intent: select_option``
> ``{'Question': 'what sign is the water carrier the zodiacal symbol for',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'sign',``
>  ``'property': 'the water carrier the zodiacal symbol for'}``
> ``___``
> ``Q: can this be used on gas stove when making polenta which needs low heat. ?``

> ``Intent: confirm``
> ``{'Question': 'can this be used on gas stove when making polenta which needs '``
>              ``'low heat.',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'be used on gas stove when making polenta which needs low heat'}``
> ``___``
> ``Q: what is the population of ohio ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the population of ohio',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the population',``
>  ``'thing': 'ohio'}``
> ``___``
> ``Q: who asked the musical question : `` have you ever been to electric lady land ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who asked the musical question :  have you ever been to electric '``
>              ``'lady land',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'asked the musical questi',``
>  ``'thing': 'have you ever been to electric lady land'}``
> ``___``
> ``Q: who shot billy the kid ?``

> ``Intent: assign_entity``
> ``{'Question': 'who shot billy the kid',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'shot billy the kid'}``
> ``___``
> ``Q: can i just throw them in trash ?``

> ``Intent: confirm``
> ``{'Question': 'can i just throw them in trash',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'just throw them in trash'}``
> ``___``
> ``Q: how many equal angles are there in an isosceles triangle ?``

> ``Intent: quantity``
> ``{'Question': 'how many equal angles are there in an isosceles triangle',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'equal angles are there in an isosceles triangle'}``
> ``___``
> ``Q: what is the quantity of american soldiers still unaccounted for from the vietnam war ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the quantity of american soldiers still unaccounted for '``
>              ``'from the vietnam war',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the quantity',``
>  ``'thing': 'american soldiers still unaccounted for from the vietnam war'}``
> ``___``
> ``Q: what product did robert conrad dare people to knock off his shoulder ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what product did robert conrad dare people to knock off his '``
>              ``'shoulder',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'product',``
>  ``'thing': 'robert conrad dare people to knock off his shoulder'}``
> ``___``
> ``Q: what articles of clothing are tokens in monopoly ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what articles of clothing are tokens in monopoly',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'monopoly',``
>  ``'thing': 'articles of clothing are tokens'}``
> ``___``
> ``Q: what 's the meaning of the latin battle cry : ad arma , ad arma . ?``

> ``Intent: relate_attributes``
> ``{'Question': "what's the meaning of the latin battle cry : ad arma  ad arma .",``
>  ``'QuestionIntent': 'relate_attributes',``
>  ``'property': 'the latin battle cry : ad arma  ad arma',``
>  ``'thing': 's the meaning'}``
> ``___``
> ``Q: can you use on a airplane ?``

> ``Intent: hability_check``
> ``{'Question': 'can you use on a airplane',``
>  ``'QuestionIntent': 'hability_check',``
>  ``'hability': 'use on a airplane'}``
> ``___``
> ``Q: who won the 1968 california democratic primary ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who won the 1968 california democratic primary',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'w',``
>  ``'thing': 'the 1968 california democratic primary'}``
> ``___``
> ``Q: who said : `` the victor will never be asked if he told the truth '' ?``

> ``Intent: assign_entity``
> ``{'Question': 'who said :  the victor will never be asked if he told the '``
>              ``"truth''",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'said :  the victor will never be asked if he told the truth'}``
> ``___``
> ``Q: what united states president had dreamed that he was assassinated ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what united states president had dreamed that he was '``
>              ``'assassinated',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'he was assassinated',``
>  ``'thing': 'united states president had dreamed th'}``
> ``___``
> ``Q: what is a green bog ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is a green bog',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'a green bog'}``
> ``___``
> ``Q: what was queen victoria 's title regarding india ?``

> ``Intent: retrieve_information``
> ``{'Question': "what was queen victoria's title regarding india",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': "queen victoria's title regarding india"}``
> ``___``
> ``Q: how many people died on d-day ?``

> ``Intent: quantity``
> ``{'Question': 'how many people died on d-day',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'people died on d-day'}``
> ``___``
> ``Q: will this fit thermador (oem: bosch) older cooktop?``

> ``Intent: confirm``
> ``{'Question': 'will this fit thermador (oem: bosch) older cooktop',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'fit thermador (oem: bosch) older cooktop'}``
> ``___``
> ``Q: who was santos-dumont ?``

> ``Intent: assign_entity``
> ``{'Question': 'who was santos-dumont',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'was santos-dumont'}``
> ``___``
> ``Q: what jewish holiday saw the start of the 1973 mideast war ?``

> ``Intent: relate_attributes``
> ``{'Question': 'what jewish holiday saw the start of the 1973 mideast war',``
>  ``'QuestionIntent': 'relate_attributes',``
>  ``'property': 'the 1973 mideast war',``
>  ``'thing': 'jewish holiday saw the start'}``
> ``___``
> ``Q: what is a jellicle cat ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is a jellicle cat',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'a jellicle cat'}``
> ``___``
> ``Q: who is the premier of china ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is the premier of china',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is the premier',``
>  ``'thing': 'china'}``
> ``___``
> ``Q: what state is john f. kennedy buried in ?``

> ``Intent: place``
> ``{'Question': 'what state is john f. kennedy buried in',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'john f. kennedy buried in'}``
> ``___``
> ``Q: give a reason for american indians oftentimes dropping out of school . ?``

> ``Intent: defend``
> ``{'Question': 'give a reason for american indians oftentimes dropping out of '``
>              ``'school .',``
>  ``'QuestionIntent': 'defend',``
>  ``'statement': 'american indians oftentimes dropping out of school'}``
> ``___``
> ``Q: when did beethoven die ?``

> ``Intent: time``
> ``{'Question': 'when did beethoven die',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'beethoven die'}``
> ``___``
> ``Q: what game 's board shows the territories of irkutsk , yakutsk and kamchatka ?``

> ``Intent: relate_attributes``
> ``{'Question': "what game's board shows the territories of irkutsk  yakutsk and "``
>              ``'kamchatka',``
>  ``'QuestionIntent': 'relate_attributes',``
>  ``'property': 'irkutsk  yakutsk and kamchatka',``
>  ``'thing': "game's board shows the territories"}``
> ``___``
> ``Q: what excuse did the nato people give for hitting the chinese embassy ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what excuse did the nato people give for hitting the chinese '``
>              ``'embassy',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'excuse',``
>  ``'thing': 'the nato people give for hitting the chinese embassy'}``
> ``___``
> ``Q: how did serfdom develop in and then leave russia ?``

> ``Intent: explanation``
> ``{'Question': 'how did serfdom develop in and then leave russia',``
>  ``'QuestionIntent': 'explanation',``
>  ``'statement': 'serfdom develop in and then leave russia'}``
> ``___``
> ``Q: who came up with the name , el nino ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who came up with the name  el nino',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'came up',``
>  ``'thing': 'the name  el nino'}``
> ``___``
> ``Q: when was john d. rockefeller born ?``

> ``Intent: time``
> ``{'Question': 'when was john d. rockefeller born',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'john d. rockefeller born'}``
> ``___``
> ``Q: where can i find information on george bush ?``

> ``Intent: place``
> ``{'Question': 'where can i find information on george bush',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'can i find information on george bush'}``
> ``___``
> ``Q: what was archy , and mehitabel ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what was archy  and mehitabel',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'archy  and mehitabel'}``
> ``___``
> ``Q: who was the first black woman to star in the folies bergeres ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the first black woman to star in the folies bergeres',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the first black woman',``
>  ``'thing': 'star in the folies bergeres'}``
> ``___``
> ``Q: who died 1 feet from where john f. kennedy did ?``

> ``Intent: assign_entity``
> ``{'Question': 'who died 1 feet from where john f. kennedy did',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'died 1 feet from where john f. kennedy did'}``
> ``___``
> ``Q: who portrayed `` rosanne rosanna-dana '' on the television show `` saturday night live '' ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who portrayed  rosanne rosanna-dana'' on the television show  "``
>              ``"saturday night live''",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'portrayed  rosanne rosanna-dana',``
>  ``'thing': 'the television show  saturday night live'}``
> ``___``
> ``Q: who portrayed dracula in hammer studios ' films ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who portrayed dracula in hammer studios' films",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'portrayed dracula',``
>  ``'thing': "hammer studios' films"}``
> ``___``
> ``Q: when is the sun closest to the earth ?``

> ``Intent: time``
> ``{'Question': 'when is the sun closest to the earth',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the sun closest to the earth'}``
> ``___``
> ``Q: who said : `` old soldiers never die ; they just fade away '' ?``

> ``Intent: assign_entity``
> ``{'Question': "who said :  old soldiers never die ; they just fade away''",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'said :  old soldiers never die ; they just fade away'}``
> ``___``
> ``Q: when were you born?``

> ``Intent: time``
> ``{'Question': 'when were you born',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'you born'}``
> ``___``
> ``Q: what is the date of boxing day ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the date of boxing day',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the date',``
>  ``'thing': 'boxing day'}``
> ``___``
> ``Q: what is latin for incompetent ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what is latin for incompetent',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'for incompetent',``
>  ``'thing': 'is lat'}``
> ``___``
> ``Q: what is a fear of parasites ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is a fear of parasites',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'a fear',``
>  ``'thing': 'parasites'}``
> ``___``
> ``Q: who discovered electricity ?``

> ``Intent: assign_entity``
> ``{'Question': 'who discovered electricity',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'discovered electricity'}``
> ``___``
> ``Q: who is rocky 's and bullwinkle 's ever-lost friend ?``

> ``Intent: assign_entity``
> ``{'Question': "who is rocky's and bullwinkle's ever-lost friend",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': "is rocky's and bullwinkle's ever-lost friend"}``
> ``___``
> ``Q: where does your hair grow the fastest ?``

> ``Intent: place``
> ``{'Question': 'where does your hair grow the fastest',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'your hair grow the fastest'}``
> ``___``
> ``Q: what does the word laser mean ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what does the word laser mean',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the word laser mean'}``
> ``___``
> ``Q: does this model have the damper included for the seven inch duct ?``

> ``Intent: confirm``
> ``{'Question': 'does this model have the damper included for the seven inch duct',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'model have the damper included for the seven inch duct'}``
> ``___``
> ``Q: what author did photographer yousuf karsh call `` the shiest man i ever met '' ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what author did photographer yousuf karsh call  the shiest man i '``
>              ``"ever met''",``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'author',``
>  ``'thing': 'photographer yousuf karsh call  the shiest man i ever met'}``
> ``___``
> ``Q: what causes the redness in your cheeks when you blush ?``

> ``Intent: causal_attribute``
> ``{'Question': 'what causes the redness in your cheeks when you blush',``
>  ``'QuestionIntent': 'causal_attribute',``
>  ``'effect': 'the redness in your cheeks',``
>  ``'thing': 'you blush'}``
> ``___``
> ``Q: who is pia zadora 's millionaire husband and mentor ?``

> ``Intent: assign_entity``
> ``{'Question': "who is pia zadora's millionaire husband and mentor",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': "is pia zadora's millionaire husband and mentor"}``
> ``___``
> ``Q: name a tiger that is extinct .``

> ``Intent: example``
> ``{'Question': 'name a tiger that is extinct .',``
>  ``'QuestionIntent': 'example',``
>  ``'thing': 'a tiger that is extinct'}``
> ``___``
> ``Q: who built the first pyramid ?``

> ``Intent: assign_entity``
> ``{'Question': 'who built the first pyramid',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'built the first pyramid'}``
> ``___``
> ``Q: when was the san francisco fire ?``

> ``Intent: time``
> ``{'Question': 'when was the san francisco fire',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the san francisco fire'}``
> ``___``
> ``Q: who is terrence malick ?``

> ``Intent: assign_entity``
> ``{'Question': 'who is terrence malick',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'is terrence malick'}``
> ``___``
> ``Q: where is the highest point in japan ?``

> ``Intent: place``
> ``{'Question': 'where is the highest point in japan',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'the highest point in japan'}``
> ``___``
> ``Q: what is the speed of the mississippi river ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the speed of the mississippi river',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the speed',``
>  ``'thing': 'the mississippi river'}``
> ``___``
> ``Q: can it be installed with a copper sink ?``

> ``Intent: hability_check``
> ``{'Question': 'can it be installed with a copper sink',``
>  ``'QuestionIntent': 'hability_check',``
>  ``'hability': 'installed with a copper sink',``
>  ``'thing': 'it'}``
> ``___``
> ``Q: in what medium is stuart hamblen considered to be the first singing cowboy ?``

> ``Intent: select_option``
> ``{'Question': 'in what medium is stuart hamblen considered to be the first '``
>              ``'singing cowboy',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'medium is stuart hamblen considered to be the first singing cowboy'}``
> ``___``
> ``Q: who liberated 19th century sicily and naples ?``

> ``Intent: assign_entity``
> ``{'Question': 'who liberated 19th century sicily and naples',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'liberated 19th century sicily and naples'}``
> ``___``
> ``Q: which killer whale died at sea world of a fungal infection ?``

> ``Intent: select_option``
> ``{'Question': 'which killer whale died at sea world of a fungal infection',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'killer whale died at sea world of a fungal infection'}``
> ``___``
> ``Q: what was mel gibson 's first movie ?``

> ``Intent: retrieve_information``
> ``{'Question': "what was mel gibson's first movie",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': "mel gibson's first movie"}``
> ``___``
> ``Q: who is the famous movie star who also acted as sewer commissioner of provo canyon , utah ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is the famous movie star who also acted as sewer '``
>              ``'commissioner of provo canyon  utah',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is the famous movie star',``
>  ``'thing': 'also acted as sewer commissioner of provo canyon  utah'}``
> ``___``
> ``Q: what was the name of the daughter of the virginia chief powhatan that married john rolfe ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what was the name of the daughter of the virginia chief powhatan '``
>              ``'that married john rolfe',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the name',``
>  ``'thing': 'the daughter of the virginia chief powhatan that married john rolfe'}``
> ``___``
> ``Q: when were fish first believed to be found on earth ?``

> ``Intent: time``
> ``{'Question': 'when were fish first believed to be found on earth',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'fish first believed to be found on earth'}``
> ``___``
> ``Q: what is the origin of the word . ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the origin of the word .',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the origin',``
>  ``'thing': 'the word'}``
> ``___``
> ``Q: who was thucydides ?``

> ``Intent: assign_entity``
> ``{'Question': 'who was thucydides',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'was thucydides'}``
> ``___``
> ``Q: what creature scares people in the film `` jaws '' ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': "what creature scares people in the film  jaws''",``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'the film  jaws',``
>  ``'thing': 'creature scares people'}``
> ``___``
> ``Q: how do i start a web based business ?``

> ``Intent: step_by_step``
> ``{'Question': 'how do i start a web based business',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'start web based business'}``
> ``___``
> ``Q: when was ozzy osbourne born ?``

> ``Intent: time``
> ``{'Question': 'when was ozzy osbourne born',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'ozzy osbourne born'}``
> ``___``
> ``Q: who painted the sistine chapel ?``

> ``Intent: assign_entity``
> ``{'Question': 'who painted the sistine chapel',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'painted the sistine chapel'}``
> ``___``
> ``Q: name the soft drink that is `` number one in the sun . '' ?``

> ``Intent: example``
> ``{'Question': "name the soft drink that is  number one in the sun .''",``
>  ``'QuestionIntent': 'example',``
>  ``'thing': 'the soft drink that is  number one in the sun'}``
> ``___``
> ``Q: who is samuel pickering ?``

> ``Intent: assign_entity``
> ``{'Question': 'who is samuel pickering',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'is samuel pickering'}``
> ``___``
> ``Q: what animals do you find in the stock market ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what animals do you find in the stock market',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'the stock market',``
>  ``'thing': 'animals do you find'}``
> ``___``
> ``Q: who did bobby fischer beat to win the world chess championship ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who did bobby fischer beat to win the world chess championship',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'did bobby fischer beat',``
>  ``'thing': 'win the world chess championship'}``
> ``___``
> ``Q: when did mount st. helen last have a significant eruption ?``

> ``Intent: time``
> ``{'Question': 'when did mount st. helen last have a significant eruption',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'mount st. helen last have a significant eruption'}``
> ``___``
> ``Q: who was the mother of the man who would not be king , the duke of windsor ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the mother of the man who would not be king  the duke of '``
>              ``'windsor',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the mother',``
>  ``'thing': 'the man who would not be king  the duke of windsor'}``
> ``___``
> ``Q: what does ` psi ' stand for ?``

> ``Intent: retrieve_information``
> ``{'Question': "what does  psi' stand for",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': "psi' stand for"}``
> ``___``
> ``Q: what u.s. congressman said : `` keep the faith , baby '' .``

> ``Intent: retrieve_information``
> ``{'Question': "what u.s. congressman said :  keep the faith  baby'' .",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'u.s. congressman said :  keep the faith  baby'}``
> ``___``
> ``Q: what was her real name ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what was her real name',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'her real name'}``
> ``___``
> ``Q: who directed the first woody woodpecker cartoon ?``

> ``Intent: assign_entity``
> ``{'Question': 'who directed the first woody woodpecker cartoon',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'directed the first woody woodpecker cartoon'}``
> ``___``
> ``Q: how do you get a broken cork out of a bottle ?``

> ``Intent: step_by_step``
> ``{'Question': 'how do you get a broken cork out of a bottle',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'you get broken cork out bottle'}``
> ``___``
> ``Q: when was the slinky invented ?``

> ``Intent: time``
> ``{'Question': 'when was the slinky invented',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the slinky invented'}``
> ``___``
> ``Q: who is the mayor of marbella ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is the mayor of marbella',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is the mayor',``
>  ``'thing': 'marbella'}``
> ``___``
> ``Q: what are the shortest and the longest songs ever produced ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what are the shortest and the longest songs ever produced',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the shortest and the longest songs ever produced'}``
> ``___``
> ``Q: who said : `` soldiers win the battles and generals get the credit '' ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who said :  soldiers win the battles and generals get the '``
>              ``"credit''",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'said :  soldiers w',``
>  ``'thing': 'the battles and generals get the credit'}``
> ``___``
> ``Q: what english word comes from the old french covrefeu , meaning cover fire ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what english word comes from the old french covrefeu  meaning '``
>              ``'cover fire',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'the old french covrefeu  meaning cover fire',``
>  ``'thing': 'english word comes'}``
> ``___``
> ``Q: when was the first american encyclopedia published ?``

> ``Intent: time``
> ``{'Question': 'when was the first american encyclopedia published',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the first american encyclopedia published'}``
> ``___``
> ``Q: which oil company almost picked a word that meant `` stalled car '' in japanese as its new international name ?``

> ``Intent: select_option``
> ``{'Question': "which oil company almost picked a word that meant  stalled car'' "``
>              ``'in japanese as its new international name',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': "oil company almost picked a word that meant  stalled car'' in "``
>            ``'japanese as its new international name'}``
> ``___``
> ``Q: what is the design of the ship titanic ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the design of the ship titanic',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the design',``
>  ``'thing': 'the ship titanic'}``
> ``___``
> ``Q: what is the meaning of w.b. yeat 's poem , `` the three hermits ?``

> ``Intent: describe_attribute``
> ``{'Question': "what is the meaning of w.b. yeat's poem   the three hermits",``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the meaning',``
>  ``'thing': "w.b. yeat's poem   the three hermits"}``
> ``___``
> ``Q: what is a nanometer ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is a nanometer',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'a nanometer'}``
> ``___``
> ``Q: who is coronado ?``

> ``Intent: assign_entity``
> ``{'Question': 'who is coronado',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'is coronado'}``
> ``___``
> ``Q: what is a virtual ip address ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is a virtual ip address',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'a virtual ip address'}``
> ``___``
> ``Q: who taught matt murdock to use his extraordinary abilities in marvel comics ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who taught matt murdock to use his extraordinary abilities in '``
>              ``'marvel comics',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'taught matt murdock',``
>  ``'thing': 'use his extraordinary abilities in marvel comics'}``
> ``___``
> ``Q: what team did baseball 's st. louis browns become ?``

> ``Intent: describe_attribute``
> ``{'Question': "what team did baseball's st. louis browns become",``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'team',``
>  ``'thing': "baseball's st. louis browns become"}``
> ``___``
> ``Q: who lived on the shores of the gitchee gumee river ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who lived on the shores of the gitchee gumee river',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'lived',``
>  ``'thing': 'the shores of the gitchee gumee river'}``
> ``___``
> ``Q: how much does a new railroad coal car cost ?``

> ``Intent: quantity``
> ``{'Question': 'how much does a new railroad coal car cost',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'does a new railroad coal car cost'}``
> ``___``
> ``Q: who was the president of vichy france ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the president of vichy france',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the president',``
>  ``'thing': 'vichy france'}``
> ``___``
> ``Q: what kind of animals were in the paleozoic era ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what kind of animals were in the paleozoic era',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'kind of animals',``
>  ``'thing': 'in the paleozoic era'}``
> ``___``
> ``Q: how many revolutions does a standard lp make in three minutes ?``

> ``Intent: quantity``
> ``{'Question': 'how many revolutions does a standard lp make in three minutes',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'revolutions does a standard lp make in three minutes'}``
> ``___``
> ``Q: who is the founder of scientology ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is the founder of scientology',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is the founder',``
>  ``'thing': 'scientology'}``
> ``___``
> ``Q: what percentage of the body is muscle ?``

> ``Intent: select_option``
> ``{'Question': 'what percentage of the body is muscle',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'percentage of the body',``
>  ``'property': 'muscle'}``
> ``___``
> ``Q: how many sonnets did shakespeare write ?``

> ``Intent: quantity``
> ``{'Question': 'how many sonnets did shakespeare write',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'sonnets did shakespeare write'}``
> ``___``
> ``Q: which water filter cap replacement (white color) should i use for this filter ?``

> ``Intent: select_option``
> ``{'Question': 'which water filter cap replacement (white color) should i use '``
>              ``'for this filter',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'water filter cap replacement (white color) should i use for this '``
>            ``'filter'}``
> ``___``
> ``Q: what spanish artist painted crucifixion ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what spanish artist painted crucifixion',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'spanish artist painted crucifixion'}``
> ``___``
> ``Q: what company is being bought by yahoo and how much is the deal worth ?``

> ``Intent: select_option``
> ``{'Question': 'what company is being bought by yahoo and how much is the deal '``
>              ``'worth',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'company',``
>  ``'property': 'being bought by yahoo and how much is the deal worth'}``
> ``___``
> ``Q: what 1966 boob tube bomb took astronauts back to prehistoric times ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what 1966 boob tube bomb took astronauts back to prehistoric '``
>              ``'times',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': '1966 boob tube bomb took astronauts back to prehistoric times'}``
> ``___``
> ``Q: what is the occupation of nicholas cage ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the occupation of nicholas cage',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the occupation',``
>  ``'thing': 'nicholas cage'}``
> ``___``
> ``Q: what is the `` coppertop '' battery ?``

> ``Intent: retrieve_information``
> ``{'Question': "what is the  coppertop'' battery",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': "the  coppertop'' battery"}``
> ``___``
> ``Q: how many referees work a soccer game ?``

> ``Intent: quantity``
> ``{'Question': 'how many referees work a soccer game',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'referees work a soccer game'}``
> ``___``
> ``Q: what 's nature 's purpose for tornadoes ?``

> ``Intent: describe_attribute``
> ``{'Question': "what's nature's purpose for tornadoes",``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': "s nature's purpose",``
>  ``'thing': 'tornadoes'}``
> ``___``
> ``Q: who was bonnie blue butler 's father ?``

> ``Intent: assign_entity``
> ``{'Question': "who was bonnie blue butler's father",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': "was bonnie blue butler's father"}``
> ``___``
> ``Q: who was the inventor of the stove ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the inventor of the stove',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the inventor',``
>  ``'thing': 'the stove'}``
> ``___``
> ``Q: what u.s. president showed a fondness for munching on bee pollen bars ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what u.s. president showed a fondness for munching on bee pollen '``
>              ``'bars',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'u.s. president showed a fondness',``
>  ``'thing': 'munching on bee pollen bars'}``
> ``___``
> ``Q: when was the de beers company founded ?``

> ``Intent: time``
> ``{'Question': 'when was the de beers company founded',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the de beers company founded'}``
> ``___``
> ``Q: when mighty mouse was conceived , what was his original name ?``

> ``Intent: relate_time_and_thing``
> ``{'Question': 'when mighty mouse was conceived  what was his original name',``
>  ``'QuestionIntent': 'relate_time_and_thing',``
>  ``'thing': 'was his original name',``
>  ``'time': 'mighty mouse was conceived'}``
> ``___``
> ``Q: who was the first man to return to space ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the first man to return to space',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the first man',``
>  ``'thing': 'return to space'}``
> ``___``
> ``Q: who wrote : `` poems are made by fools like me but only god can make a tree '' ?``

> ``Intent: assign_entity``
> ``{'Question': 'who wrote :  poems are made by fools like me but only god can '``
>              ``"make a tree''",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'wrote :  poems are made by fools like me but only god can make '``
>               ``'a tree'}``
> ``___``
> ``Q: what double talking `` professor '' holds a doctorate in nothing ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': "what double talking  professor'' holds a doctorate in nothing",``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'nothing',``
>  ``'thing': "double talking  professor'' holds a doctorate"}``
> ``___``
> ``Q: what do i need to do to take my dog with me to live in dominica , west indies for a year ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what do i need to do to take my dog with me to live in dominica  '``
>              ``'west indies for a year',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'dominica  west indies for a year',``
>  ``'thing': 'do i need to do to take my dog with me to live'}``
> ``___``
> ``Q: is it accurate ?``

> ``Intent: confirm``
> ``{'Question': 'is it accurate',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'accurate'}``
> ``___``
> ``Q: who was the first english circumnavigator of the globe ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the first english circumnavigator of the globe',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the first english circumnavigator',``
>  ``'thing': 'the globe'}``
> ``___``
> ``Q: what nevada center has been dubbed the biggest little city in the world ?``

> ``Intent: select_option``
> ``{'Question': 'what nevada center has been dubbed the biggest little city in '``
>              ``'the world',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'nevada center',``
>  ``'property': 'been dubbed the biggest little city in the world'}``
> ``___``
> ``Q: what south american city has the world 's highest commercial landing field ?``

> ``Intent: select_option``
> ``{'Question': "what south american city has the world's highest commercial "``
>              ``'landing field',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'south american city',``
>  ``'property': "the world's highest commercial landing field"}``
> ``___``
> ``Q: who was with patricia hearst the night she was kidnaped ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was with patricia hearst the night she was kidnaped',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was',``
>  ``'thing': 'patricia hearst the night she was kidnaped'}``
> ``___``
> ``Q: what is the student population at the university of massachusetts in amherst ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the student population at the university of '``
>              ``'massachusetts in amherst',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the student population at the university',``
>  ``'thing': 'massachusetts in amherst'}``
> ``___``
> ``Q: who invented baseball ?``

> ``Intent: assign_entity``
> ``{'Question': 'who invented baseball',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'invented baseball'}``
> ``___``
> ``Q: what was the first lifesaver flavor ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what was the first lifesaver flavor',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the first lifesaver flavor'}``
> ``___``
> ``Q: what is the origin and the meaning of the name , `` hajo ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the origin and the meaning of the name   hajo',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the origin and the meaning',``
>  ``'thing': 'the name   hajo'}``
> ``___``
> ``Q: who invented the lawnmower ?``

> ``Intent: assign_entity``
> ``{'Question': 'who invented the lawnmower',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'invented the lawnmower'}``
> ``___``
> ``Q: what beer advertised that it had `` three rings '' ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': "what beer advertised that it had  three rings''",``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'it had  three rings',``
>  ``'thing': 'beer advertised th'}``
> ``___``
> ``Q: who won the 1967 academy award for best actor ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who won the 1967 academy award for best actor',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'w',``
>  ``'thing': 'the 1967 academy award for best actor'}``
> ``___``
> ``Q: is this antimicrobial ?``

> ``Intent: confirm``
> ``{'Question': 'is this antimicrobial',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'antimicrobial'}``
> ``___``
> ``Q: which is the largest clock , diameter wise , in europe ?``

> ``Intent: select_option``
> ``{'Question': 'which is the largest clock  diameter wise  in europe',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'is the largest clock  diameter wise  in europe'}``
> ``___``
> ``Q: what kind of wine is spumante ?``

> ``Intent: select_option``
> ``{'Question': 'what kind of wine is spumante',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'kind of wine',``
>  ``'property': 'spumante'}``
> ``___``
> ``Q: where is the kalahari desert ?``

> ``Intent: place``
> ``{'Question': 'where is the kalahari desert',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'the kalahari desert'}``
> ``___``
> ``Q: what do italians call florence ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what do italians call florence',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'italians call florence'}``
> ``___``
> ``Q: who won world war ii ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who won world war ii',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'w',``
>  ``'thing': 'world war ii'}``
> ``___``
> ``Q: what war did the wanna-go-home riots occur after ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what war did the wanna-go-home riots occur after',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'war',``
>  ``'thing': 'the wanna-go-home riots occur after'}``
> ``___``
> ``Q: what are liver enzymes ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what are liver enzymes',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'liver enzymes'}``
> ``___``
> ``Q: what stadium do the miami dolphins play their home games in ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what stadium do the miami dolphins play their home games in',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'stadium do the miami dolphins play their home games in'}``
> ``___``
> ``Q: who do herb and tootsie live next door to ?``

> ``Intent: assign_entity``
> ``{'Question': 'who do herb and tootsie live next door to',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'do herb and tootsie live next door to'}``
> ``___``
> ``Q: what asian country has a bill of rights for cows ?``

> ``Intent: select_option``
> ``{'Question': 'what asian country has a bill of rights for cows',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'asian country',``
>  ``'property': 'a bill of rights for cows'}``
> ``___``
> ``Q: who was the author of the book about computer hackers called `` the cuckoo 's egg : tracking a spy through the maze of computer espionage '' ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the author of the book about computer hackers called  '``
>              ``"the cuckoo's egg : tracking a spy through the maze of computer "``
>              ``"espionage''",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the author',``
>  ``'thing': "the book about computer hackers called  the cuckoo's egg : tracking "``
>           ``'a spy through the maze of computer espionage'}``
> ``___``
> ``Q: what sun-blasted , 14-mile wide valley is just north of the mojave desert ?``

> ``Intent: select_option``
> ``{'Question': 'what sun-blasted  14-mile wide valley is just north of the '``
>              ``'mojave desert',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'sun-blasted  14-mile wide valley',``
>  ``'property': 'just north of the mojave desert'}``
> ``___``
> ``Q: how many south american countries have the letter z in their names ?``

> ``Intent: quantity``
> ``{'Question': 'how many south american countries have the letter z in their '``
>              ``'names',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'south american countries have the letter z in their names'}``
> ``___``
> ``Q: what does `` janelle '' mean ?``

> ``Intent: retrieve_information``
> ``{'Question': "what does  janelle'' mean",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': "janelle'' mean"}``
> ``___``
> ``Q: who were the picts ?``

> ``Intent: assign_entity``
> ``{'Question': 'who were the picts',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'were the picts'}``
> ``___``
> ``Q: what 1920s cowboy star rode tony the wonder horse ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what 1920s cowboy star rode tony the wonder horse',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': '1920s cowboy star rode tony the wonder horse'}``
> ``___``
> ``Q: where are the leading medical groups specializing in lung diseases ?``

> ``Intent: place``
> ``{'Question': 'where are the leading medical groups specializing in lung '``
>              ``'diseases',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'the leading medical groups specializing in lung diseases'}``
> ``___``
> ``Q: when superman needs to get away from it all , where does he go ?``

> ``Intent: relate_time_and_place``
> ``{'Question': 'when superman needs to get away from it all  where does he go',``
>  ``'QuestionIntent': 'relate_time_and_place',``
>  ``'location': 'does he go',``
>  ``'time': 'superman needs to get away from it all'}``
> ``___``
> ``Q: who produces spumante ?``

> ``Intent: assign_entity``
> ``{'Question': 'who produces spumante',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'produces spumante'}``
> ``___``
> ``Q: what is the longest place name in the u.s. ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what is the longest place name in the u.s.',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'the u.s',``
>  ``'thing': 'is the longest place name'}``
> ``___``
> ``Q: who is the `` queen mother '' ?``

> ``Intent: assign_entity``
> ``{'Question': "who is the  queen mother''",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'is the  queen mother'}``
> ``___``
> ``Q: what is the definition of a cascade ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the definition of a cascade',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the definition',``
>  ``'thing': 'a cascade'}``
> ``___``
> ``Q: what is the speed of the mississippi river ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the speed of the mississippi river',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the speed',``
>  ``'thing': 'the mississippi river'}``
> ``___``
> ``Q: is it loud ?``

> ``Intent: confirm``
> ``{'Question': 'is it loud', 'QuestionIntent': 'confirm', 'statement': 'loud'}``
> ``___``
> ``Q: what desert has been called the garden of allah ?``

> ``Intent: select_option``
> ``{'Question': 'what desert has been called the garden of allah',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'desert',``
>  ``'property': 'been called the garden of allah'}``
> ``___``
> ``Q: what is the longest-running television series ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what is the longest-running television series',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'series',``
>  ``'thing': 'is the longest-running televisi'}``
> ``___``
> ``Q: how much would it cost to purchase a 2-foot-square party tent , with sides , ?``

> ``Intent: quantity``
> ``{'Question': 'how much would it cost to purchase a 2-foot-square party tent  '``
>              ``'with sides',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'would it cost to purchase a 2-foot-square party tent  with sides'}``
> ``___``
> ``Q: who was the 15th century fire-and-brimstone monk who gained control of florence but ended burnt at the stake ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the 15th century fire-and-brimstone monk who gained '``
>              ``'control of florence but ended burnt at the stake',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the 15th century fire-and-brimstone monk',``
>  ``'thing': 'gained control of florence but ended burnt at the stake'}``
> ``___``
> ``Q: what new middle school was built in philadelphia , pennsylvania last year ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what new middle school was built in philadelphia  pennsylvania '``
>              ``'last year',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'philadelphia  pennsylvania last year',``
>  ``'thing': 'new middle school was built'}``
> ``___``
> ``Q: name the poet of the poem which begins : i do not know much about gods ; but i think that the river is a strong brown god-sullen , and untamed ?``

> ``Intent: select_option``
> ``{'Question': 'name the poet of the poem which begins : i do not know much '``
>              ``'about gods ; but i think that the river is a strong brown '``
>              ``'god-sullen  and untamed',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'name the poet of the poem',``
>  ``'property': 'begins : i do not know much about gods ; but i think that the '``
>              ``'river is a strong brown god-sullen  and untamed'}``
> ``___``
> ``Q: how do you say 2 in latin ?``

> ``Intent: step_by_step``
> ``{'Question': 'how do you say 2 in latin',``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': 'you say 2 latin'}``
> ``___``
> ``Q: why do people get calluses ?``

> ``Intent: explanation``
> ``{'Question': 'why do people get calluses',``
>  ``'QuestionIntent': 'explanation',``
>  ``'statement': 'people get calluses'}``
> ``___``
> ``Q: what is the oldest website on the internet ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what is the oldest website on the internet',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'the internet',``
>  ``'thing': 'is the oldest website'}``
> ``___``
> ``Q: when did spielberg direct `` jaws '' ?``

> ``Intent: time``
> ``{'Question': "when did spielberg direct  jaws''",``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'spielberg direct  jaws'}``
> ``___``
> ``Q: who made you?``

> ``Intent: assign_entity``
> ``{'Question': 'who made you',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'made you'}``
> ``___``
> ``Q: is the freezer frost free ?``

> ``Intent: confirm``
> ``{'Question': 'is the freezer frost free',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'freezer frost free'}``
> ``___``
> ``Q: what is a language spoken by the sioux ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is a language spoken by the sioux',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'a language spoken by the sioux'}``
> ``___``
> ``Q: what do players try to do when the music stops in a game of musical chairs ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what do players try to do when the music stops in a game of '``
>              ``'musical chairs',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'players try to do when the music stops in a game',``
>  ``'thing': 'musical chairs'}``
> ``___``
> ``Q: which came first , according to genesis 1 : 2 : 22 - the chicken or the egg ?``

> ``Intent: select_option``
> ``{'Question': 'which came first  according to genesis 1 : 2 : 22 - the chicken '``
>              ``'or the egg',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'came first  according to genesis 1 : 2 : 22 - the chicken or the '``
>            ``'egg'}``
> ``___``
> ``Q: does it work for whirlpool duet ht - washer/dryer from 2005 ?``

> ``Intent: confirm``
> ``{'Question': 'does it work for whirlpool duet ht - washer/dryer from 2005',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'work for whirlpool duet ht - washer/dryer from 2005'}``
> ``___``
> ``Q: who was the lawyer who represented randy steven craft ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the lawyer who represented randy steven craft',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the lawyer',``
>  ``'thing': 'represented randy steven craft'}``
> ``___``
> ``Q: can this tank be used for black water ?``

> ``Intent: confirm``
> ``{'Question': 'can this tank be used for black water',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'tank be used for black water'}``
> ``___``
> ``Q: what is betsy ross famous for ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is betsy ross famous for',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'betsy ross famous for'}``
> ``___``
> ``Q: which two products use a tiger as their symbol ?``

> ``Intent: select_option``
> ``{'Question': 'which two products use a tiger as their symbol',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'two products use a tiger as their symbol'}``
> ``___``
> ``Q: what is the lowest level of the american judiciary ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the lowest level of the american judiciary',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the lowest level',``
>  ``'thing': 'the american judiciary'}``
> ``___``
> ``Q: who did jackie kennedy commission to write the death of a president ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who did jackie kennedy commission to write the death of a '``
>              ``'president',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'did jackie kennedy commissi',``
>  ``'thing': 'to write the death of a president'}``
> ``___``
> ``Q: what 19th-century painter died in the marquesas islands ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what 19th-century painter died in the marquesas islands',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'the marquesas islands',``
>  ``'thing': '19th-century painter died'}``
> ``___``
> ``Q: how many shots can a stock m16 hold ?``

> ``Intent: quantity``
> ``{'Question': 'how many shots can a stock m16 hold',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'shots can a stock m16 hold'}``
> ``___``
> ``Q: what is the difference between a generator and an alternator ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is the difference between a generator and an alternator',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the difference between a generator and an alternator'}``
> ``___``
> ``Q: how do you say `` fresh '' in spanish ?``

> ``Intent: step_by_step``
> ``{'Question': "how do you say  fresh'' in spanish",``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': "you say fresh'' spanish"}``
> ``___``
> ``Q: what type of hunting are retrievers used for ?``

> ``Intent: relate_attributes``
> ``{'Question': 'what type of hunting are retrievers used for',``
>  ``'QuestionIntent': 'relate_attributes',``
>  ``'property': 'hunting are retrievers used for',``
>  ``'thing': 'type'}``
> ``___``
> ``Q: who played for the chicago bears , houston oilers and oakland raiders in a 26-year pro football career ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who played for the chicago bears  houston oilers and oakland '``
>              ``'raiders in a 26-year pro football career',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'played',``
>  ``'thing': 'the chicago bears  houston oilers and oakland raiders in a 26-year '``
>           ``'pro football career'}``
> ``___``
> ``Q: who says , `` if you don 't look good , we don 't look good '' ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who says   if you don't look good  we don't look good''",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'says   if you d',``
>  ``'thing': "t look good  we don't look good"}``
> ``___``
> ``Q: what country did king wenceslas rule ?``

> ``Intent: place``
> ``{'Question': 'what country did king wenceslas rule',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'king wenceslas rule'}``
> ``___``
> ``Q: what do manatees eat ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what do manatees eat',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'manatees eat'}``
> ``___``
> ``Q: what is the fear of cockroaches called ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the fear of cockroaches called',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the fear',``
>  ``'thing': 'cockroaches called'}``
> ``___``
> ``Q: what causes pneumonia ?``

> ``Intent: causal_attribute``
> ``{'Question': 'what causes pneumonia',``
>  ``'QuestionIntent': 'causal_attribute',``
>  ``'effect': 'pneumonia'}``
> ``___``
> ``Q: what was the education system in the 1960 's ?``

> ``Intent: retrieve_information``
> ``{'Question': "what was the education system in the 1960's",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': "the education system in the 1960's"}``
> ``___``
> ``Q: who sings the themes for `` dawson 's creek '' and `` felicity '' ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who sings the themes for  dawson's creek'' and  felicity''",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'sings the themes',``
>  ``'thing': "dawson's creek'' and  felicity"}``
> ``___``
> ``Q: does this come with the case ?``

> ``Intent: confirm``
> ``{'Question': 'does this come with the case',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'come with the case'}``
> ``___``
> ``Q: what college produced the most winning super bowl quarterbacks ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what college produced the most winning super bowl quarterbacks',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'college produced the most winning super bowl quarterbacks'}``
> ``___``
> ``Q: whose biography by maurice zolotow is titled shooting star ?``

> ``Intent: responsible_entity``
> ``{'Question': 'whose biography by maurice zolotow is titled shooting star',``
>  ``'QuestionIntent': 'responsible_entity',``
>  ``'thing': 'biography by maurice zolotow is titled shooting star'}``
> ``___``
> ``Q: what is dry ice ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is dry ice',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'dry ice'}``
> ``___``
> ``Q: what is olestra ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is olestra',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'olestra'}``
> ``___``
> ``Q: who was the second man to walk on the moon ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the second man to walk on the moon',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the second man',``
>  ``'thing': 'walk on the moon'}``
> ``___``
> ``Q: who sings angel eyes from the 80 's ?``

> ``Intent: assign_entity``
> ``{'Question': "who sings angel eyes from the 80's",``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': "sings angel eyes from the 80's"}``
> ``___``
> ``Q: can it show temperature in celsius degrees ?``

> ``Intent: confirm``
> ``{'Question': 'can it show temperature in celsius degrees',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'show temperature in celsius degrees'}``
> ``___``
> ``Q: what was the name of the movie that starred sharon stone and arnold schwarzenegger ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what was the name of the movie that starred sharon stone and '``
>              ``'arnold schwarzenegger',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the name',``
>  ``'thing': 'the movie that starred sharon stone and arnold schwarzenegger'}``
> ``___``
> ``Q: how many jews were executed in concentration camps during wwii ?``

> ``Intent: quantity``
> ``{'Question': 'how many jews were executed in concentration camps during wwii',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'jews were executed in concentration camps during wwii'}``
> ``___``
> ``Q: who is imam hussain ben ali whom shia people believe in ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who is imam hussain ben ali whom shia people believe in',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'is imam hussa',``
>  ``'thing': 'ben ali whom shia people believe in'}``
> ``___``
> ``Q: why do horseshoes bring luck ?``

> ``Intent: explanation``
> ``{'Question': 'why do horseshoes bring luck',``
>  ``'QuestionIntent': 'explanation',``
>  ``'statement': 'horseshoes bring luck'}``
> ``___``
> ``Q: who has more dna - a man or a woman ?``

> ``Intent: assign_entity``
> ``{'Question': 'who has more dna - a man or a woman',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'has more dna - a man or a woman'}``
> ``___``
> ``Q: who is the pope ?``

> ``Intent: assign_entity``
> ``{'Question': 'who is the pope',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'is the pope'}``
> ``___``
> ``Q: how does a copier work ?``

> ``Intent: explanation``
> ``{'Question': 'how does a copier work',``
>  ``'QuestionIntent': 'explanation',``
>  ``'statement': 'a copier work'}``
> ``___``
> ``Q: what is the second hardest substance ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is the second hardest substance',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'the second hardest substance'}``
> ``___``
> ``Q: what product on the market is good for hiding facial scars ?``

> ``Intent: select_option``
> ``{'Question': 'what product on the market is good for hiding facial scars',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'product on the market',``
>  ``'property': 'good for hiding facial scars'}``
> ``___``
> ``Q: when it 's time to relax , what one beer stands clear ?``

> ``Intent: relate_time_and_thing``
> ``{'Question': "when it's time to relax  what one beer stands clear",``
>  ``'QuestionIntent': 'relate_time_and_thing',``
>  ``'thing': 'one beer stands clear',``
>  ``'time': "it's time to relax"}``
> ``___``
> ``Q: what 's the second-largest island in the world ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': "what's the second-largest island in the world",``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'the world',``
>  ``'thing': 's the second-largest island'}``
> ``___``
> ``Q: when was the nfl established ?``

> ``Intent: time``
> ``{'Question': 'when was the nfl established',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the nfl established'}``
> ``___``
> ``Q: what are the distinct physical characterstics of the arabian horse ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what are the distinct physical characterstics of the arabian '``
>              ``'horse',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the distinct physical characterstics',``
>  ``'thing': 'the arabian horse'}``
> ``___``
> ``Q: where can i find a case on individuals with disabilities education act of 1991 ?``

> ``Intent: place``
> ``{'Question': 'where can i find a case on individuals with disabilities '``
>              ``'education act of 1991',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'can i find a case on individuals with disabilities education act of '``
>           ``'1991'}``
> ``___``
> ``Q: what is the highest mountain in the world ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what is the highest mountain in the world',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'in the world',``
>  ``'thing': 'is the highest mounta'}``
> ``___``
> ``Q: when was the first practical commercial typewriter marketed ?``

> ``Intent: time``
> ``{'Question': 'when was the first practical commercial typewriter marketed',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the first practical commercial typewriter marketed'}``
> ``___``
> ``Q: when did the carolingian period begin ?``

> ``Intent: time``
> ``{'Question': 'when did the carolingian period begin',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the carolingian period begin'}``
> ``___``
> ``Q: what four forms does gold occur in ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what four forms does gold occur in',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'four forms',``
>  ``'thing': 'gold occur in'}``
> ``___``
> ``Q: what baseball star turned down a  , 000-a-year contract because he felt he had n't earned it ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what baseball star turned down a   000-a-year contract because '``
>              ``"he felt he had n't earned it",``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'baseball star turned down a   000-a-year contract because he felt '``
>           ``"he had n't earned it"}``
> ``___``
> ``Q: what is a firewall ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is a firewall',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'a firewall'}``
> ``___``
> ``Q: who replies `` i know '' to princess leia 's confession `` i love you '' in the empire strikes back ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who replies  i know'' to princess leia's confession  i love "``
>              ``"you'' in the empire strikes back",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'replies  i know',``
>  ``'thing': "princess leia's confession  i love you'' in the empire strikes back"}``
> ``___``
> ``Q: who was the original humpty dumpty ?``

> ``Intent: assign_entity``
> ``{'Question': 'who was the original humpty dumpty',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'was the original humpty dumpty'}``
> ``___``
> ``Q: what does nn o `` mean when used as a prefix in irish surnames ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what does nn o  mean when used as a prefix in irish surnames',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'nn o  mean when used as a prefix in irish surnames'}``
> ``___``
> ``Q: where is the actress , marion davies , buried ?``

> ``Intent: place``
> ``{'Question': 'where is the actress  marion davies  buried',``
>  ``'QuestionIntent': 'place',``
>  ``'thing': 'the actress  marion davies  buried'}``
> ``___``
> ``Q: what shrubs can be planted that will be safe from deer ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what shrubs can be planted that will be safe from deer',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'will be safe from deer',``
>  ``'thing': 'shrubs can be planted th'}``
> ``___``
> ``Q: what time do we go to the mall ?``

> ``Intent: time``
> ``{'Question': 'what time do we go to the mall',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'we go to the mall'}``
> ``___``
> ``Q: when was `` the great depression '' ?``

> ``Intent: time``
> ``{'Question': "when was  the great depression''",``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'the great depression'}``
> ``___``
> ``Q: what movie tour of the roman empire features the admonition : `` row well and live '' ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what movie tour of the roman empire features the admonition :  '``
>              ``"row well and live''",``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'row well and live',``
>  ``'thing': 'movie tour of the roman empire features the admoniti'}``
> ``___``
> ``Q: what is the origin of the expression `` tout de suite '' ?``

> ``Intent: describe_attribute``
> ``{'Question': "what is the origin of the expression  tout de suite''",``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the origin',``
>  ``'thing': 'the expression  tout de suite'}``
> ``___``
> ``Q: how many types of dogs ' tails are there - three ?``

> ``Intent: quantity``
> ``{'Question': "how many types of dogs' tails are there - three",``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': "types of dogs' tails are there - three"}``
> ``___``
> ``Q: how many months does it take the moon to revolve around the earth ?``

> ``Intent: quantity``
> ``{'Question': 'how many months does it take the moon to revolve around the '``
>              ``'earth',``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': 'months does it take the moon to revolve around the earth'}``
> ``___``
> ``Q: what tv comediennes 's characters include former movie star nora desmond , secretary mrs. wiggins and a housewife named eunice ?``

> ``Intent: retrieve_information``
> ``{'Question': "what tv comediennes's characters include former movie star nora "``
>              ``'desmond  secretary mrs. wiggins and a housewife named eunice',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': "tv comediennes's characters include former movie star nora desmond  "``
>           ``'secretary mrs. wiggins and a housewife named eunice'}``
> ``___``
> ``Q: what is the normal resting heart rate of a healthy adult ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the normal resting heart rate of a healthy adult',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the normal resting heart rate',``
>  ``'thing': 'a healthy adult'}``
> ``___``
> ``Q: how do you solve `` rubik 's cube '' ?``

> ``Intent: step_by_step``
> ``{'Question': "how do you solve  rubik's cube''",``
>  ``'QuestionIntent': 'step_by_step',``
>  ``'query': "you solve rubik's cube"}``
> ``___``
> ``Q: what is a dental root canal ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what is a dental root canal',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'a dental root canal'}``
> ``___``
> ``Q: who was the famous door-to-door brush salesman ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the famous door-to-door brush salesman',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the famous door',``
>  ``'thing': 'door brush salesman'}``
> ``___``
> ``Q: what part did john peter zenger play in the deveopment of the newspaper in america ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what part did john peter zenger play in the deveopment of the '``
>              ``'newspaper in america',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'part',``
>  ``'thing': 'john peter zenger play in the deveopment of the newspaper in '``
>           ``'america'}``
> ``___``
> ``Q: what do dogs and cats have in common?``

> ``Intent: common_attributes``
> ``{'Question': 'what do dogs and cats have in common',``
>  ``'QuestionIntent': 'common_attributes',``
>  ``'object': 'cats have',``
>  ``'subject': 'what do dogs'}``
> ``___``
> ``Q: what color bottles do good rhine wines come in ?``

> ``Intent: retrieve_information``
> ``{'Question': 'what color bottles do good rhine wines come in',``
>  ``'QuestionIntent': 'retrieve_information',``
>  ``'thing': 'color bottles do good rhine wines come in'}``
> ``___``
> ``Q: what film or films has jude law appeared in ?``

> ``Intent: select_option``
> ``{'Question': 'what film or films has jude law appeared in',``
>  ``'QuestionIntent': 'select_option',``
>  ``'option': 'film or films',``
>  ``'property': 'jude law appeared in'}``
> ``___``
> ``Q: when do you plant winter wheat ?``

> ``Intent: time``
> ``{'Question': 'when do you plant winter wheat',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'you plant winter wheat'}``
> ``___``
> ``Q: who was chairman of the senate select committee that tried to get to the bottom of watergate ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was chairman of the senate select committee that tried to '``
>              ``'get to the bottom of watergate',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was chairman',``
>  ``'thing': 'the senate select committee that tried to get to the bottom of '``
>           ``'watergate'}``
> ``___``
> ``Q: how many beatles ' records went #1 ?``

> ``Intent: quantity``
> ``{'Question': "how many beatles' records went #1",``
>  ``'QuestionIntent': 'quantity',``
>  ``'thing': "beatles' records went #1"}``
> ``___``
> ``Q: what is the latitude and longitude of el paso , texas ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the latitude and longitude of el paso  texas',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the latitude and longitude',``
>  ``'thing': 'el paso  texas'}``
> ``___``
> ``Q: what is the size of the largest akita ?``

> ``Intent: describe_attribute``
> ``{'Question': 'what is the size of the largest akita',``
>  ``'QuestionIntent': 'describe_attribute',``
>  ``'property': 'the size',``
>  ``'thing': 'the largest akita'}``
> ``___``
> ``Q: what function does a community 's water tower serve ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': "what function does a community's water tower serve",``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': "does a community's water tower serve",``
>  ``'thing': 'functi'}``
> ``___``
> ``Q: what hollywood dog died in the arms of jean harlow in 1932 ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what hollywood dog died in the arms of jean harlow in 1932',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'the arms of jean harlow in 1932',``
>  ``'thing': 'hollywood dog died'}``
> ``___``
> ``Q: when did rococo painting and architecture flourish ?``

> ``Intent: time``
> ``{'Question': 'when did rococo painting and architecture flourish',``
>  ``'QuestionIntent': 'time',``
>  ``'thing': 'rococo painting and architecture flourish'}``
> ``___``
> ``Q: are there six filters for the price shown ?``

> ``Intent: confirm``
> ``{'Question': 'are there six filters for the price shown',``
>  ``'QuestionIntent': 'confirm',``
>  ``'statement': 'six filters for the price shown'}``
> ``___``
> ``Q: what is the largest city on the great lakes ?``

> ``Intent: relate_place_and_thing``
> ``{'Question': 'what is the largest city on the great lakes',``
>  ``'QuestionIntent': 'relate_place_and_thing',``
>  ``'location': 'the great lakes',``
>  ``'thing': 'is the largest city'}``
> ``___``
> ``Q: who was darius ?``

> ``Intent: assign_entity``
> ``{'Question': 'who was darius',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'was darius'}``
> ``___``
> ``Q: who is prince naseem hamed ?``

> ``Intent: assign_entity``
> ``{'Question': 'who is prince naseem hamed',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'is prince naseem hamed'}``
> ``___``
> ``Q: who was the architect of central park ?``

> ``Intent: relate_to_entity``
> ``{'Question': 'who was the architect of central park',``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 'was the architect',``
>  ``'thing': 'central park'}``
> ``___``
> ``Q: who painted mother and child ?``

> ``Intent: assign_entity``
> ``{'Question': 'who painted mother and child',``
>  ``'QuestionIntent': 'assign_entity',``
>  ``'statement': 'painted mother and child'}``
> ``___``
> ``Q: who 's won the most oscars for costume design ?``

> ``Intent: relate_to_entity``
> ``{'Question': "who's won the most oscars for costume design",``
>  ``'QuestionIntent': 'relate_to_entity',``
>  ``'entity': 's w',``
>  ``'thing': 'the most oscars for costume design'}``
> ``___``

