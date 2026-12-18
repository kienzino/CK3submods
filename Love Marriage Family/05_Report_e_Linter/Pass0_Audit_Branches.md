# Pass 0 Branch Audit (Sub-Mod Only — Non Distruttivo)

- **Blocchi sub-mod ispezionati:** 42
- **Blocchi con rami devianti / non tradotti:** 20

## `LMF_RelationToMePossessive` (217 rami)
- **Call-site EN:** `{'other': 7, 'det:my': 33, 'det:your': 2, 'det:her': 1}` | **Tipi IT:** `{'indef_poss': 1, 'prep': 212, 'bare': 4}` | **Non tradotti:** 0
- **Target suggerito:** bare (tutti senza articolo)
  - `CHARACTER_NAME_MY` (`indef_poss`): EN=`` | IT=`tuo`
  - `relation_travel_leader_female_possessive` (`bare`): EN=`` | IT=`maestro carovaniere`
  - `relation_travel_leader_male_possessive` (`bare`): EN=`` | IT=`maestro carovaniere`
  - `relation_peasant_affair_female_possessive` (`bare`): EN=`` | IT=`one-time... #EMP del conoscente#!`
  - `relation_peasant_affair_male_possessive` (`bare`): EN=`` | IT=`one-time... #EMP della conoscente#!`

## `dinner_rival_reason` (24 rami)
- **Call-site EN:** `{'other': 1}` | **Tipi IT:** `{'bare': 17, 'def_art': 7}` | **Non tradotti:** 0
- **Target suggerito:** bare (tutti senza articolo)
  - `dinner_rival_reason_victim` (`def_art`): EN=`[second.GetFirstNamePossessiveNoTooltip] ongoing bullying of [ROOT.Char.GetFirstNameNoTooltip] was undoubtedly responsible.` | IT=`Le continue prepotenze di [second.GetFirstNameNoTooltip] ai danni di [ROOT.Char.GetFirstNameNoTooltip] ne sono state senza dubbio la causa.`
  - `dinner_rival_reason_them_cynical` (`def_art`): EN=`[second.GetFirstNamePossessiveNoTooltip] cynical views on [ROOT.Char.GetFaith.GetNameNoTooltip] had clearly been prompting [ROOT.Char.GetFirstNamePossessiveNoTooltip] ire.` | IT=`Le idee ciniche di [second.GetFirstNameNoTooltip] sulla fede [ROOT.Char.GetFaith.GetNameNoTooltip] avevano palesemente suscitato l’ira di [ROOT.Char.GetFirstNameNoTooltip].`
  - `dinner_rival_reason_them_pious` (`def_art`): EN=`[second.GetFirstNamePossessiveNoTooltip] holier-than-thou [second.GetFaith.GetReligion.GetAdjectiveNoTooltip] piety had clearly been getting on [ROOT.Char.GetFirstNamePossessiveNoTooltip] nerves.` | IT=`L’ostentata devozione [second.GetFaith.GetReligion.GetAdjectiveNoTooltip] di [second.GetFirstNameNoTooltip] aveva palesemente dato ai nervi a [ROOT.Char.GetFirstNameNoTooltip].`
  - `dinner_rival_reason_hostile_religion` (`def_art`): EN=`[second.GetFirstNamePossessiveNoTooltip] [second.GetFaith.GetAdjectiveNoTooltip] beliefs clearly did a great deal to prompt [ROOT.Char.GetFirstNamePossessiveNoTooltip] pious ire.` | IT=`Le credenze di fede [second.GetFaith.GetAdjectiveNoTooltip] di [second.GetFirstNameNoTooltip] hanno palesemente contribuito ad accendere la pia ira di [ROOT.Char.GetFirstNameNoTooltip].`
  - `dinner_rival_reason_hates` (`def_art`): EN=`[ROOT.Char.GetFirstNamePossessiveNoTooltip] clear hatred of [second.GetFirstNameNoTooltip] was plain for everyone to see.` | IT=`Il palese odio di [ROOT.Char.GetFirstNameNoTooltip] verso [second.GetFirstNameNoTooltip] era evidente a tutti.`
  - `dinner_rival_reason_grudge` (`def_art`): EN=`the simmering grudge between the two clearly lay beneath it all.` | IT=`il rancore covato tra i due era palesemente alla base di tutto.`
  - `dinner_rival_reason_incompatible` (`def_art`): EN=`the two of them have always been like fire and water, so this is no great surprise.` | IT=`i due sono sempre stati come il fuoco e l’acqua, quindi non è una grande sorpresa.`

## `dinner_rival_root_reason` (13 rami)
- **Call-site EN:** `{'start': 1}` | **Tipi IT:** `{'bare': 11, 'prep': 2}` | **Non tradotti:** 0
- **Target suggerito:** bare (tutti senza articolo)
  - `dinner_rival_root_reason_execution` (`prep`): EN=`At first, [ROOT.Char.GetSheHe] complained bitterly about the execution. Again.` | IT=`All’inizio si è lamentat[Select_CString(ROOT.Char.IsFemale, 'a', 'o')] amaramente per l’esecuzione. Di nuovo.`
  - `dinner_rival_reason_root_unknown` (`prep`): EN=`What it was all about? I honestly cannot recall.` | IT=`Di cosa si trattasse? Onestamente non riesco a ricordarlo.`

## `disinherit_best_trait` (11 rami)
- **Call-site EN:** `{'other': 1}` | **Tipi IT:** `{'bare': 7, 'indef_poss': 3, 'prep': 1}` | **Non tradotti:** 0
- **Target suggerito:** bare (tutti senza articolo)
  - `lmf_interaction.0001.best.zealous` (`indef_poss`): EN=`a faithful and zealous [ROOT.Char.GetFaith.GetAdherentNameNoTooltip]?\"\n\n` | IT=`un esempio di fede e zelo come ogni [ROOT.Char.GetFaith.GetAdherentNameNoTooltip]?\"\n\n`
  - `lmf_interaction.0001.best.levelheaded` (`prep`): EN=`solid and levelheaded? I can be trusted to keep my wits about me at the worst of times, and you know it.\"\n\n` | IT=`d’animo saldo ed equilibrato? Ci si può fidare che io mantenga la lucidità nei momenti peggiori, e lo sapete bene.\"\n\n`
  - `lmf_interaction.0001.best.benevolent` (`indef_poss`): EN=`a [ROOT.Char.GetWomanMan] of virtue? Surely a liege who is pure of heart can only bring our dynasty honor?\"\n\n` | IT=`[Select_CString(ROOT.Char.IsFemale, 'una', 'un')] [ROOT.Char.GetWomanMan] virtuos[Select_CString(ROOT.Char.IsFemale, 'a', 'o')]? Di certo un signore puro di cuore può solo recare onore alla nostra dinastia?\"\n\n`
  - `lmf_interaction.0001.best.proud` (`indef_poss`): EN=`a proud member of the [ROOT.Char.GetDynasty.GetBaseNameNoTooltip] dynasty?\"\n\n` | IT=`un membro orgoglioso della dinastia [ROOT.Char.GetDynasty.GetBaseNameNoTooltip]?\"\n\n`

## `disinherit_worst_trait` (14 rami)
- **Call-site EN:** `{'start': 1}` | **Tipi IT:** `{'prep': 2, 'bare': 10, 'indef_poss': 2}` | **Non tradotti:** 0
- **Target suggerito:** bare (tutti senza articolo)
  - `lmf_interaction.0001.worst.unintelligent` (`prep`): EN=`unintelligent, someone who cannot be trusted with the decisions required of a ruler. Yet am I not also ` | IT=`di scarso ingegno, qualcuno cui non si possono affidare le decisioni richieste a chi governa. Eppure non sono forse anche `
  - `lmf_interaction.0001.worst.deviant` (`indef_poss`): EN=`some kind of sexual deviant, unworthy of being given a title. Yet am I not also ` | IT=`una sorta di deviante sessuale, immeritevole di ricevere un titolo. Eppure non sono forse anche `
  - `lmf_interaction.0001.worst.cowardly` (`indef_poss`): EN=`a coward, without any manner of backbone. Yet am I not also ` | IT=`una persona codarda, priva di qualsiasi spina dorsale. Eppure non sono forse anche `
  - `lmf_interaction.0001.worst.malicious` (`prep`): EN=`too malicious, somehow lacking in the good character required of a ruler. Yet am I not also ` | IT=`d’indole troppo malvagia, in qualche modo senza la rettitudine richiesta a chi governa. Eppure non sono forse anche `

## `first_random_spouse_remarkable_comment` (5 rami)
- **Call-site EN:** `{'prep:about': 1}` | **Tipi IT:** `{'def_art': 1, 'bare': 4}` | **Non tradotti:** 0
- **Target suggerito:** omogeneo (tutti bare oppure tutti def_art compatibili coi call-site)
  - `lmf_spouse_rem_fallback1` (`def_art`): EN=`the choice of [ROOT.GetCharacter.GetHerHis] outfit that day` | IT=`la scelta del suo abito quel giorno`

## `first_spouse_remarkable_comment` (18 rami)
- **Call-site EN:** `{'prep:about': 2}` | **Tipi IT:** `{'def_art': 6, 'bare': 12}` | **Non tradotti:** 0
- **Target suggerito:** omogeneo (tutti bare oppure tutti def_art compatibili coi call-site)
  - `lmf_spouse_rem_pregnant` (`def_art`): EN=`the obvious state of her pregnancy` | IT=`lo stato evidente della sua gravidanza`
  - `lmf_spouse_rem_albino` (`def_art`): EN=`the paleness of [ROOT.GetCharacter.GetHerHis] albino skin` | IT=`il pallore della sua pelle albina`
  - `lmf_spouse_rem_disfigured` (`def_art`): EN=`[ROOT.GetCharacter.GetHerHis] terrible and tragic disfigurement` | IT=`la sua terribile e tragica deturpazione`
  - `lmf_spouse_rem_beautiful_female` (`def_art`): EN=`her extraordinary beauty` | IT=`la sua straordinaria bellezza`
  - `lmf_spouse_rem_strong` (`def_art`): EN=`his obvious power and strength` | IT=`la sua evidente forza e prestanza`
  - `lmf_spouse_rem_fallback1` (`def_art`): EN=`the choice of [ROOT.GetCharacter.GetHerHis] outfit that day` | IT=`la scelta del suo abito quel giorno`

## `first_spouse_reputation_comment` (13 rami)
- **Call-site EN:** `{'prep:about': 2}` | **Tipi IT:** `{'def_art': 12, 'bare': 1}` | **Non tradotti:** 0
- **Target suggerito:** omogeneo (tutti bare oppure tutti def_art compatibili coi call-site)
  - `lmf_spouse_rep_fallback1` (`bare`): EN=`baseless rumors conjured from nothing` | IT=`dicerie infondate inventate dal nulla`

## `lmf_extoll_trait` (12 rami)
- **Call-site EN:** `{'start': 21}` | **Tipi IT:** `{'bare': 2}` | **Non tradotti:** 10
- **Target suggerito:** bare (tutti senza articolo)
  - `lmf_extoll_beauty_good_3` (`untranslated`): EN=`[GetTrait('beauty_good_3').GetNameNoTooltip( ROOT.GetCharacter )|l] as well as ` | IT=`[GetTrait('beauty_good_3').GetNameNoTooltip( ROOT.GetCharacter )|l] as well as `
  - `lmf_extoll_intellect_good_3` (`untranslated`): EN=`a [GetTrait('intellect_good_3').GetNameNoTooltip( ROOT.GetCharacter )|l] as well as ` | IT=`a [GetTrait('intellect_good_3').GetNameNoTooltip( ROOT.GetCharacter )|l] as well as `
  - `lmf_extoll_beauty_good_2` (`untranslated`): EN=`[GetTrait('beauty_good_2').GetNameNoTooltip( ROOT.GetCharacter )|l] as well as ` | IT=`[GetTrait('beauty_good_2').GetNameNoTooltip( ROOT.GetCharacter )|l] as well as `
  - `lmf_extoll_intellect_good_2` (`untranslated`): EN=`[GetTrait('intellect_good_2').GetNameNoTooltip( ROOT.GetCharacter )|l] as well as ` | IT=`[GetTrait('intellect_good_2').GetNameNoTooltip( ROOT.GetCharacter )|l] as well as `
  - `lmf_extoll_beauty_good_1` (`untranslated`): EN=`[GetTrait('beauty_good_1').GetNameNoTooltip( ROOT.GetCharacter )|l] as well as ` | IT=`[GetTrait('beauty_good_1').GetNameNoTooltip( ROOT.GetCharacter )|l] as well as `
  - `lmf_extoll_intellect_good_1` (`untranslated`): EN=`[GetTrait('intellect_good_1').GetNameNoTooltip( ROOT.GetCharacter )|l] as well as ` | IT=`[GetTrait('intellect_good_1').GetNameNoTooltip( ROOT.GetCharacter )|l] as well as `
  - `lmf_extoll_physique_good_2` (`untranslated`): EN=`[GetTrait('physique_good_2').GetNameNoTooltip( ROOT.GetCharacter )|l] as well as ` | IT=`[GetTrait('physique_good_2').GetNameNoTooltip( ROOT.GetCharacter )|l] as well as `
  - `lmf_extoll_physique_good_1` (`untranslated`): EN=`[GetTrait('physique_good_1').GetNameNoTooltip( ROOT.GetCharacter )|l] as well as ` | IT=`[GetTrait('physique_good_1').GetNameNoTooltip( ROOT.GetCharacter )|l] as well as `
  - `lmf_extoll_shrewd` (`untranslated`): EN=`[GetTrait('shrewd').GetNameNoTooltip( ROOT.GetCharacter )|l] as well as ` | IT=`[GetTrait('shrewd').GetNameNoTooltip( ROOT.GetCharacter )|l] as well as `
  - `lmf_extoll_strong` (`untranslated`): EN=`[GetTrait('strong').GetNameNoTooltip( ROOT.GetCharacter )|l] as well as ` | IT=`[GetTrait('strong').GetNameNoTooltip( ROOT.GetCharacter )|l] as well as `

## `lmf_extoll_virtues` (33 rami)
- **Call-site EN:** `{'other': 2}` | **Tipi IT:** `{'indef_poss': 7, 'prep': 1, 'bare': 25}` | **Non tradotti:** 0
- **Target suggerito:** bare (tutti senza articolo)
  - `lmf_extoll_knight` (`indef_poss`): EN=`a skilled warrior who could be of use to you as a [ROOT.Char.Custom('KnightCultureNoTooltipLowercase')].` | IT=`[Select_CString(ROOT.Char.IsFemale, 'una guerriera esperta', 'un guerriero esperto')] che potrebbe esserti utile come [ROOT.Char.Custom('KnightCultureNoTooltipLowercase')].`
  - `lmf_extoll_physician` (`indef_poss`): EN=`a learned [ROOT.GetCharacter.GetWomanMan] who could serve as your [GetCourtPositionType('court_physician_court_position').GetNameNoTooltip()|l]?` | IT=`[Select_CString(ROOT.GetCharacter.IsFemale, 'una', 'un')] [ROOT.GetCharacter.GetWomanMan] di grande cultura che potrebbe servire come tuo [GetCourtPositionType('court_physician_court_position').GetNameNoTooltip()|l]?`
  - `lmf_extoll_court_tutor` (`indef_poss`): EN=`a learned [ROOT.GetCharacter.GetWomanMan] who could perhaps serve as your [GetCourtPositionType('court_tutor_court_position').GetNameNoTooltip()|l]?` | IT=`[Select_CString(ROOT.GetCharacter.IsFemale, 'una', 'un')] [ROOT.GetCharacter.GetWomanMan] di grande cultura che potrebbe forse servire come tuo [GetCourtPositionType('court_tutor_court_position').GetNameNoTooltip()|l]?`
  - `lmf_extoll_antiquarian` (`indef_poss`): EN=`a learned [ROOT.GetCharacter.GetWomanMan] who could perhaps serve as your [GetCourtPositionType('antiquarian_court_position').GetNameNoTooltip()|l]?` | IT=`[Select_CString(ROOT.GetCharacter.IsFemale, 'una', 'un')] [ROOT.GetCharacter.GetWomanMan] di grande cultura che potrebbe forse servire come tuo [GetCourtPositionType('antiquarian_court_position').GetNameNoTooltip()|l]?`
  - `lmf_extoll_seneschal` (`indef_poss`): EN=`a skilled [ROOT.GetCharacter.GetWomanMan] who could perhaps serve as your [GetCourtPositionType('seneschal_court_position').GetNameNoTooltip()|l]?` | IT=`[Select_CString(ROOT.GetCharacter.IsFemale, 'una', 'un')] [ROOT.GetCharacter.GetWomanMan] capace che potrebbe forse servire come tuo [GetCourtPositionType('seneschal_court_position').GetNameNoTooltip()|l]?`
  - `lmf_extoll_musician` (`prep`): EN=`a talented artist who could perhaps serve as your [GetCourtPositionType('court_musician_court_position').GetNameNoTooltip()|l]?` | IT=`di grande talento artistico e potrebbe forse servire come tuo [GetCourtPositionType('court_musician_court_position').GetNameNoTooltip()|l]?`
  - `lmf_extoll_poet` (`indef_poss`): EN=`a talented writer who could perhaps serve as your [GetCourtPositionType('court_poet_court_position').GetNameNoTooltip()|l]?` | IT=`una penna di grande talento che potrebbe forse servire come tuo [GetCourtPositionType('court_poet_court_position').GetNameNoTooltip()|l]?`
  - `lmf_extoll_forgiving_me` (`indef_poss`): EN=`a decent [ROOT.GetCharacter.GetWomanMan], and I will make a good [ROOT.GetCharacter.GetWifeHusband].` | IT=`[Select_CString(ROOT.GetCharacter.IsFemale, 'una', 'un')] [ROOT.GetCharacter.GetWomanMan] perbene, e sarò [Select_CString(ROOT.GetCharacter.IsFemale, 'una buona', 'un buon')] [ROOT.GetCharacter.GetWifeHusband].`

## `lmf_intro_activity_short` (11 rami)
- **Call-site EN:** `{'obj': 4, 'other': 14, 'prep:for': 1, 'prep:of': 3, 'prep:with': 2}` | **Tipi IT:** `{'def_art': 10, 'bare': 1}` | **Non tradotti:** 0
- **Target suggerito:** omogeneo (tutti bare oppure tutti def_art compatibili coi call-site)
  - `intro_activity_short_garrison` (`bare`): EN=`watching [Select_CString( ROOT.GetCharacter.IsLocalPlayer, 'me', ROOT.GetCharacter.GetHerHim )] fight` | IT=`veder[Select_CString(ROOT.GetCharacter.IsLocalPlayer, 'mi', Select_CString(ROOT.GetCharacter.IsFemale, 'la', 'lo'))] combattere`

## `lmf_neg_reaction` (46 rami)
- **Call-site EN:** `{}` | **Tipi IT:** `{'bare': 24, 'prep': 16, 'indef_poss': 6}` | **Non tradotti:** 0
- **Target suggerito:** omogeneo (tutti bare oppure tutti def_art compatibili coi call-site)
  - `lmf_neg_reaction_dumb` (`prep`): EN=`a bit of a simpleton!` | IT=`di mente un po’ semplice!`
  - `lmf_neg_reaction_weak_male` (`indef_poss`): EN=`a frail weakling!` | IT=`un debole mingherlino!`
  - `lmf_neg_reaction_dwarf` (`prep`): EN=`a dwarf!` | IT=`di statura così minuscola!`
  - `lmf_neg_reaction_giant` (`prep`): EN=`an enormous giant!` | IT=`di statura gigantesca!`
  - `lmf_neg_reaction_hunchbacked` (`prep`): EN=`a hunchback!` | IT=`dalla schiena gobba!`
  - `lmf_neg_reaction_albino` (`prep`): EN=`an albino!` | IT=`di carnagione albina!`
  - `lmf_neg_reaction_leper` (`prep`): EN=`a leper! An actual leper!` | IT=`in preda alla lebbra! Davvero in preda alla lebbra!`
  - `lmf_neg_reaction_scaly` (`prep`): EN=`covered in scales!` | IT=`con la pelle piena di squame!`
  - `lmf_neg_reaction_bit_older` (`indef_poss`): EN=`a bit too old, isn't [second.GetSheHe]?` | IT=`un po’ troppo anzian[Select_CString(second.IsFemale, 'a', 'o')], non è vero?`
  - `lmf_neg_reaction_lesser` (`prep`): EN=`from a lesser family!` | IT=`di una famiglia inferiore!`
  - `lmf_neg_reaction_wrathful` (`prep`): EN=`got the most terrible temper!` | IT=`di un carattere davvero terribile!`
  - `lmf_neg_reaction_deceitful` (`indef_poss`): EN=`a cheat and a liar!` | IT=`una persona falsa e sleale!`
  - `lmf_neg_reaction_craven` (`indef_poss`): EN=`a coward without the slightest backbone!` | IT=`una persona vile e senza spina dorsale!`
  - `lmf_neg_reaction_bold` (`prep`): EN=`utterly and completely full of [second.GetHerselfHimself]!` | IT=`del tutto pien[Select_CString(second.IsFemale, 'a', 'o')] di [second.GetHerselfHimself]!`
  - `lmf_neg_reaction_lustful_female` (`prep`): EN=`got very loose morals!` | IT=`di costumi fin troppo facili!`
  - ... (+7 altri rami)

## `lmf_pos_reaction` (16 rami)
- **Call-site EN:** `{}` | **Tipi IT:** `{'bare': 8, 'indef_poss': 5, 'def_art': 2, 'prep': 1}` | **Non tradotti:** 0
- **Target suggerito:** omogeneo (tutti bare oppure tutti def_art compatibili coi call-site)
  - `lmf_pos_reaction_beauty_3` (`indef_poss`): EN=`one of the most [Select_CString( second.IsFemale, 'beautiful', 'handsome' )] [second.Custom('WomenMenGirlsBoys')] in [second.GetCurrentLocation.GetTitle.GetHolder.GetTopLiege.GetPrimaryTitle.GetNameNoTierNoTooltip]!` | IT=`[Select_CString( second.IsFemale, 'una delle più belle', 'uno dei più avvenenti' )] [second.Custom('WomenMenGirlsBoys')] di [second.GetCurrentLocation.GetTitle.GetHolder.GetTopLiege.GetPrimaryTitle.GetNameNoTierNoTooltip]!`
  - `lmf_pos_reaction_intellect_3` (`indef_poss`): EN=`one of the most brilliant [second.Custom('WomenMenGirlsBoys')] in [second.GetCurrentLocation.GetTitle.GetHolder.GetTopLiege.GetPrimaryTitle.GetNameNoTierNoTooltip]!` | IT=`[Select_CString( second.IsFemale, 'una delle più brillanti', 'uno dei più brillanti' )] [second.Custom('WomenMenGirlsBoys')] di [second.GetCurrentLocation.GetTitle.GetHolder.GetTopLiege.GetPrimaryTitle.GetNameNoTierNoTooltip]!`
  - `lmf_pos_reaction_liege_kin` (`def_art`): EN=`the [second.GetLiege.GetTitleAsNameNoTooltip] of [second.GetLiege.GetPrimaryTitle.GetNameNoTierNoTooltip]'s [second.GetLiege.Custom2('LMF_RelationToMeShort', second )]!` | IT=`[Select_CString(second.IsFemale, 'la', 'il')] [second.GetLiege.Custom2('LMF_RelationToMeShort', second )] [second.GetLiege.Custom('ITA_del_Char_L')][second.GetLiege.GetTitleAsNameNoTooltip] di [second.GetLiege.GetPrimaryTitle.GetNameNoTierNoTooltip]!`
  - `lmf_pos_reaction_family` (`prep`): EN=`from a truly great family!` | IT=`di una famiglia davvero illustre!`
  - `lmf_pos_reaction_alike` (`def_art`): EN=`the sort of [second.Custom('WomanManGirlBoy')] I'd get on well with!` | IT=`il genere di [second.Custom('WomanManGirlBoy')] con cui andrei d’accordo!`
  - `lmf_pos_reaction_virtuous` (`indef_poss`): EN=`a good [second.GetFaith.GetAdherentNameNoTooltip] [second.Custom('WomanManGirlBoy')]!` | IT=`[Select_CString(second.IsFemale, 'una brava', 'un bravo')] [second.Custom('WomanManGirlBoy')] di credo [second.GetFaith.GetAdherentNameNoTooltip]!`
  - `lmf_pos_reaction_friend` (`indef_poss`): EN=`a friend of mine!` | IT=`una persona a me amica!`
  - `lmf_pos_reaction_like` (`indef_poss`): EN=`a wonderful [second.Custom('WomanManGirlBoy')]!` | IT=`[Select_CString(second.IsFemale, 'una meravigliosa', 'un meraviglioso')] [second.Custom('WomanManGirlBoy')]!`

## `lmf_type_of_request` (5 rami)
- **Call-site EN:** `{'start': 1}` | **Tipi IT:** `{'bare': 4, 'prep': 1}` | **Non tradotti:** 0
- **Target suggerito:** bare (tutti senza articolo)
  - `lmf_request_annoying` (`prep`): EN=`Surely it is no trouble` | IT=`Di certo non è un disturbo`

## `my_relation_by_name` (25 rami)
- **Call-site EN:** `{'other': 13, 'start': 12, 'det:that': 3, 'prep:than': 1, 'prep:by': 1}` | **Tipi IT:** `{'bare': 6, 'indef_poss': 8, 'char_titled': 8}` | **Non tradotti:** 3
- **Target suggerito:** omogeneo (tutti bare oppure tutti def_art compatibili coi call-site)
  - `lmf_my_firstname_extended_relative_spouse_relation` (`untranslated`): EN=`[ROOT.Char.Custom2('direct_address_by_familiarity', SCOPE.sC('second').GetPrimarySpouse)]'s [second.GetWifeHusband], [second.GetTitledFirstNameNoTooltip],` | IT=`[ROOT.Char.Custom2('direct_address_by_familiarity', SCOPE.sC('second').GetPrimarySpouse)]'s [second.GetWifeHusband], [second.GetTitledFirstNameNoTooltip],`
  - `lmf_my_male_cousin_child_relation` (`untranslated`): EN=`[ROOT.Char.Custom2('direct_address_by_familiarity', SCOPE.sC('second').GetFather)]'s [AddLocalizationIf( LessThan_int32( second.GetAge, '(int32)13' ), 'young ' )][second.Custom('DaughterSon')], [second.GetFirstNameNoTooltip],` | IT=`[ROOT.Char.Custom2('direct_address_by_familiarity', SCOPE.sC('second').GetFather)]'s [AddLocalizationIf( LessThan_int32( second.GetAge, '(int32)13' ), 'young ' )][second.Custom('DaughterSon')], [second.GetFirstNameNoTooltip],`
  - `lmf_my_female_cousin_child_relation` (`untranslated`): EN=`[ROOT.Char.Custom2('direct_address_by_familiarity', SCOPE.sC('second').GetMother)]'s [AddLocalizationIf( LessThan_int32( second.GetAge, '(int32)13' ), 'young ' )][second.Custom('DaughterSon')], [second.GetFirstNameNoTooltip],` | IT=`[ROOT.Char.Custom2('direct_address_by_familiarity', SCOPE.sC('second').GetMother)]'s [AddLocalizationIf( LessThan_int32( second.GetAge, '(int32)13' ), 'young ' )][second.Custom('DaughterSon')], [second.GetFirstNameNoTooltip],`

## `random_spouse_remarkable_comment` (9 rami)
- **Call-site EN:** `{'prep:as': 1}` | **Tipi IT:** `{'def_art': 2, 'bare': 7}` | **Non tradotti:** 0
- **Target suggerito:** omogeneo (tutti bare oppure tutti def_art compatibili coi call-site)
  - `lmf_spouse_rem_fallback1` (`def_art`): EN=`the choice of [ROOT.GetCharacter.GetHerHis] outfit that day` | IT=`la scelta del suo abito quel giorno`
  - `lmf_spouse_rem_fallback2` (`def_art`): EN=`[ROOT.GetCharacter.GetHerHis] hair or whether or not [ROOT.GetCharacter.GetSheHe] smiled enough` | IT=`i suoi capelli o se avesse sorriso abbastanza`

## `second_random_spouse_remarkable_comment` (4 rami)
- **Call-site EN:** `{'prep:as': 1}` | **Tipi IT:** `{'def_art': 1, 'bare': 3}` | **Non tradotti:** 0
- **Target suggerito:** omogeneo (tutti bare oppure tutti def_art compatibili coi call-site)
  - `lmf_spouse_rem_fallback2` (`def_art`): EN=`[ROOT.GetCharacter.GetHerHis] hair or whether or not [ROOT.GetCharacter.GetSheHe] smiled enough` | IT=`i suoi capelli o se avesse sorriso abbastanza`

## `second_spouse_remarkable_comment` (17 rami)
- **Call-site EN:** `{'prep:as': 1}` | **Tipi IT:** `{'bare': 12, 'def_art': 5}` | **Non tradotti:** 0
- **Target suggerito:** omogeneo (tutti bare oppure tutti def_art compatibili coi call-site)
  - `lmf_spouse_rem_albino` (`def_art`): EN=`the paleness of [ROOT.GetCharacter.GetHerHis] albino skin` | IT=`il pallore della sua pelle albina`
  - `lmf_spouse_rem_disfigured` (`def_art`): EN=`[ROOT.GetCharacter.GetHerHis] terrible and tragic disfigurement` | IT=`la sua terribile e tragica deturpazione`
  - `lmf_spouse_rem_beautiful_female` (`def_art`): EN=`her extraordinary beauty` | IT=`la sua straordinaria bellezza`
  - `lmf_spouse_rem_strong` (`def_art`): EN=`his obvious power and strength` | IT=`la sua evidente forza e prestanza`
  - `lmf_spouse_rem_fallback2` (`def_art`): EN=`[ROOT.GetCharacter.GetHerHis] hair or whether or not [ROOT.GetCharacter.GetSheHe] smiled enough` | IT=`i suoi capelli o se avesse sorriso abbastanza`

## `second_spouse_reputation_comment` (8 rami)
- **Call-site EN:** `{'other': 1}` | **Tipi IT:** `{'def_art': 7, 'bare': 1}` | **Non tradotti:** 0
- **Target suggerito:** def_art (tutti con articolo il/la/l’...)
  - `lmf_spouse_rep_fallback2` (`bare`): EN=`imaginary tales from who-knows-where` | IT=`racconti immaginari venuti da chissà dove`

## `spouse_court_introduction` (17 rami)
- **Call-site EN:** `{'vocative': 1}` | **Tipi IT:** `{'bare': 16, 'prep': 1}` | **Non tradotti:** 0
- **Target suggerito:** vocative/bare (no articolo)
  - `lmf_spouse_court_benevolent` (`prep`): EN=`was hesitant at first. Yet the sheer gentleness of [ROOT.GetCharacter.GetHerHis] nature was obvious for all to see, and it wasn't long before half the court adored [ROOT.GetCharacter.GetHerHim] and [ROOT.GetCharacter.GetSheHe] moved among them with a kind and familiar smile as if [ROOT.GetCharacter.GetSheHe]'d been here for ages` | IT=`all’inizio si mostrò esitante. Eppure la schietta mitezza della sua indole era evidente a tutti: non passò molto prima che metà della corte [Select_CString(ROOT.GetCharacter.IsFemale, 'la', 'lo')] adorasse, e presto si muoveva tra i presenti con un sorriso gentile e familiare, come se fosse lì da sempre`
