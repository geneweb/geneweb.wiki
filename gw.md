---
title: "Archive format description"
description: "Description of the .gw format"
draft: false
---

The .gw source file format is used by GeneWeb to create a genealogy base (using the gwc command). GeneWeb is also capable of producing a .gw file, for archival or exchange.

The .gw file format is text based, machine as well as human readable, allowing for editing with any classical text editor and program manipulation. The .gw format is the best form for archival of a base and for exchange with other GeneWeb users. GeneWeb is also capable of creating and producing GEDCOM format files, but the compatibility is not guaranteed (no information is lost as GeneWeb keep in textual notes any GEDCOM information it does not know how to handle).

With GeneWeb version 7.00, the .gw format has been augmented to allow for events (**gwplus**, see section [General structure of a .gw file](#General_structure_of_a_.gw_file "wikilink") below). At this time, a .gw file does not remember the GeneWeb version it was created with. This may change.

<span style="color: red">Warning</span>: older versions of GeneWeb (< 7.00) cannot read the gwplus extensions of the .gw files. To alleviate this problem, the gwu command has been augmented to include an option (-old_gw) which transfers into the notes field any incompatible information.

## Documentation writing style guide

- Text that should appear "as is" will be **bold**.
- Words in *italic* are replaced by their effective value. Their first letter is uppercase, e.g. *HusbandLastName*
- Parameters between `[brackets]` are optionals.
- Parameters separated by `|` are alternatives: only one choice is selected.

Definition example:

<pre>
<b>fam</b> <i>HusbandLastName FirstName[<b>.</b>Number]</i> <b>+</b> <i>[WeddingDate]</i> [<b>#mp</b> <i>WeddingPlace</i>] <i>WifeLastName FirstName[<b>.</b>Number]</i>
</pre>

Valid examples:

```
fam CORNO Joseph_Marie_Vincent + THOMAS Marie_Julienne
fam CORNO Alain.1 +25/11/1728 #mp Ile-aux-Moines CAUZIC Marie
```

## Dates

Dates formats adhere to the european standard: `dd/mm/yyyy`, `yyyy`, `mm/yyyy`. An unknown but mandatory dates is `0`.

Prefix modifiers can be used to specify precision: `about`, `before`, `maybe` `after`, `or` and `between`.

| Type de date | Caractère spécial | Exemple |
| ------------ | ----------------- | --------------- |
| About | ~ | ~10/5/1990 |
| May be | ? | ?10/5/1990 |
| Before | < | <10/5/1990 |
| After | > | >10/5/1990 |
| Or | &#124; | 10/5/1990&#124;1991 |
| Between | .. | 10/5/1990..1991 |

The calendar is Gregorian by default. Add the corresponding letter at the end of the date for other calenders:
- `J` for Julian (e.g. `10/5/1990J`)
- `F` for French Republic (e.g. `10/5/1990F`)
- `H` for Hebrew (e.g. `10/9/5750H`)

To enter a date in simple text form, prefix it with `0` and write it between parenthesis: `0(5_Mai_1990)`

## Space character

Spaces within text are replaced by underscore `_` (except in notes and in some comments): `Marie_Julienne`

## Referencing a person

The same person may be referenced several times in a .gw file; as a parent, as a child or as a relation (witness, god parent, ...). LastName, FirstName and occurence number (if necessary) must match exactly for GeneWeb to establish the correspondence.

## General structure of a .gw file

<pre>
[<b>encoding: utf-8</b>] # (optional) redefines text encoding to be utf-8 instead of iso-8859-1
[<b>gwplus</b>]          # (optional) specifies that this file follows the gwplus instead of gw format
</pre>

any number of the following :

<pre>
<i>Family</i>        # start token is <b>fam</b>
<i>PersonalNote</i>  # start token is <b>notes</b>
<i>Relations</i>     # start token is <b>rel</b>
<i>PersonEvents</i>  # start token is <b>pevt</b> (specific to gwplus)
<i>DataBaseNotes</i> # start token is <b>notes-db</b> (only one)`
<i>ExtendedPages</i> # start token is <b>pages-ext</b>
<i>WizardNotes</i>   # start token is <b>wizard-note</b> (potentially one for each wizard)
</pre>

See in the sections below the end token for each block.

## Main structure: family

The principal information structuring a GeneWeb base is the "family". A family is comprised of a Husband, a Wife and Children (note that the sex verification of husband and wife can be turned off). Personal information (DoB, etc.) is attached to children. If a spouse does not have parents, its personal informations are inserted after its name in the family definition.

**Case #1:** Both spouses are already mentioned as child of a family.

<pre>
<b>fam</b> <i>HusbandLastName FirstName</i>[<b>.</b><i>Number</i>] <b>+</b>[<i>WeddingDate</i>] [<b>#sep</b> | <b>-</b> <i>DivorceDate</i>] [<b>#nm</b> | <b>#eng</b>] [<b>#noment</b>] [<b>#mp</b> <i>WeddingPlace</i>] [<b>#ms</b> <i>WeddingSource</i>] <i>WifeLastName FirstName</i>[<b>.</b><i>Number</i>]
[<b>wit</b>[ <b>m</b>| <b>f</b>|]<b>:</b> <i>Witness (use Person format) ] # possibly several entries</i>
[<b>src</b> <i>Family source</i>]
[<b>comm</b> <i>Family comments in free format</i>]
[<b>cbp</b> <i>common children birth place</i>]
[<b>csrc</b> <i>common children source</i>]
[<b>fevt </b>
   <i>FamilyEvent (multiples)</i>
<b>end</b> <b>fevt</b>]
[<b>beg</b>
<b>-</b> [<b>h</b> | <b>f</b> |  ] <i>Child Person (use Person format) # possibly several entries</i>
<b>end</b>]
</pre>

- If the spouses are not married (relation), insert the tag `#nm`. If they are engaged, use`#eng`.
- If the spouses are separated, use `#sep`. If they are divorced, use `-` and provide the (optional) divorce date.
- If *ChildLastName* is absent, that of the father will be used.
- All the information associated with the `fam` tag must appear on a single line.
- Tags `wit`, `src`and `comm` follow on separate lines, after `fam`. They are optionals.
- If the child sex is unknown, no `h` nor `f` after the `-` (dash).

If the family has no child, the tags **beg**/**end** can be omitted :

```
fam HEYDENREICH Gaspard +1719 TRESCH Rosine_Catherine
```

**Case #2:** One or both spouses are not already listed as child of a family. Enter their personal information as you would do for a child. See section [#Personal informations](#Personal_informations "wikilink") below for more details.

Example: Direct entry of personal information of John Corno, born in 1935 at Soisy, married in 1997) :

```
fam Corno John 1935 #bp Soisy +1997 Rempp Zabeth
```

If there is no personal information associated with a person, then enter the number `0` following his LastName/FirstName which will be used as default DoB and mark that this person is not defined anywhere else. If the spouse is unknown, provide two question mark separated by a space (`? ?`):

```
fam Diemer Patrick 0 + Heidenreich Sylvie 0
fam Doe John 0 + ? ?
```

### FamilyEvent structure

This sub-section is specific to **gwplus** format.

<pre>
<i>FamilyEventName</i> [<i>EventDate</i>] [<b>#p</b> <i>EventPlace</i>] [<b>#s</b> <i>EventSource</i>]
[<b>wit</b>[ <b>m</b>| <b>f</b>|]<b>:</b> <i>Person</i>]
[<b>note</b> <i>Free text (no "_"!) until next FamilyEventName or <b>end_fevt</b></i>] # note is optionnal
</pre>

<pre>
<i>FamilyEventNames:</i>
<b>#marr</b>  -> (Efam_Marriage)
<b>#nmar</b>  -> (Efam_NoMarriage)
<b>#nmen</b>  -> (Efam_NoMention)
<b>#enga</b>  -> (Efam_Engage)
<b>#div</b>   -> (Efam_Divorce)
<b>#sep</b>   -> (Efam_Separated)
<b>#anul</b>  -> (Efam_Annulation)
<b>#marb</b>  -> (Efam_MarriageBann)
<b>#marc</b>  -> (Efam_MarriageContract)
<b>#marl</b>  -> (Efam_MarriageLicense)
<b>#pacs</b>  -> (Efam_PACS)
<b>#resi</b>  -> (Efam_Residence)
<b>#strng</b> -> (Efam_Name strng)
</pre>

Note that certain events may be described both within personal information in a `fam` record (`#mp` = marriage place) and in an `fevt` sub-record (`#p` = place of event). The same information will appear at both places for events such as marriage. In the case of hand edited source files, the information appearing in the `fevt` sub-record takes precedence over the information kept in the `fam` line (this means that if no information appears in the `fevt` sub-record, the information on the `fam` line will be lost).

Note that the `+` token in the `fam` line indicates the beginning of a relation description, and does not necessarily imply a marriage : the tag `#nm` in the `fam` line, or `#nmar` in the `fevt` sub-record indicates a relation without marriage. If `#nm` and `#nmar` are absent, then a marriage is assumed.

The tag `#noment` in the `fam` line or `#nmen` in the `fevt` sub-record creates a relation event with no name.

## Personal information

Personal information may appear next to a child on a `fam` record, or next to the spouse description of the person is not described as a child elsewhere. Personal information may also appear in relation structures (`rel`, see section below) if it is impossible to put it in a family structure (for example, for an adopted child).

The strict minimum for personal information is LastName, FirstName, optional occurence number and à as DoB.:

```
Corno Yann 0
```

For a child, DoB is not mandatory.

In summary DoB (Date of Birth) is only mandatory if the person is a parent, or has a DoD. In this last case, if the DoB is unknown, use `0`.

Example : Maurice, DoB unknown, died in 1935 in Caen :

```
Corno Maurice 0 1935 #dp Caen
```

The full format definition for a person follows:

<pre>
<i>LastName FirstName</i>[<b>.</b><i>Number</i>] [<b>(</b><i>PublicName</i><b>)</b>] [<b>#nick</b> <i>Qualifier</i>] [<b>{</b><i>FirstNameAlias</i><b>}</b>] [<b>#salias</b> <i>SurnameAlias</i>] [<b>#alias</b> <i>Alias</i>] [[<i>Title (see Title section)</i>]] [<b>#apubl</b> | <b>#apriv</b>] [<b>#image</b> <i>ImageFilePath</i>] [<b>#occu</b> <i>Occupation</i>] [<b>#src</b> <i>PersonSource</i>] <i>DateOfBirth</i>  [<b>#bp</b> <i>PlaceOfBirth</i>] [<b>#bs</b> <i>BirthSource</i>] [<b>!</b><i>BaptizeDate</i>] [<b>#pp</b> <i>BaptizePlace</i>] [<b>#ps</b> <i>BaptizeSource</i>] [<b>#od</b>] [<i>DateOfDeath</i>] [<b>#dp</b> <i>PlaceOfDeath</i>] [<b>#ds</b> <i>DeathSource</i>] [<b>#buri</b> [<i>BurialDate</i>] | <b>#crem</b> [<i>CremationDate</i>]] [<b>#rp</b> <i>BurialPlace</i>] [<b>#rs</b> <i>BurialSource</i>]
</pre>

- See comments above about DoB obligations.
- If one does not know wether a person is still alive, use `?` for DoD (Date of Death).
- If the person is "obviously" dead (born more than 150 ago for instance) use the `#od` tag (evolution after GeneWeb 5.?).
- If the person died in its early years, use the `#mj` tag.
- `#apubl` and `#apriv` provide access control: Public (anybody) or Private (wizards or friends). If nothing is provided, the "If Titles" rule applies.

The kind of death may be specified with a prefix modifier:

| Type of death | Special character | Example |
| ------------- | ----------------- | ---------- |
| Killed | k | k10/5/1990 |
| Murdered | m | m10/5/1990 |
| Executed | e | e10/5/1990 |
| Disappeared | s | s10/5/1990 |

Use the **#buri** or **#crem** tags to specify burial or cremation details.

### Titles

While titles are part of the personal information section, they are described here in more details for better understanding. Titles are describer between brackets `[ ]` (Ooops, those brackets are full part of the format ...). If there are multiple titles, they are appended one after the other with a new bracket pair.

```
[TitleName<b>:</b>Title<b>:</b>TitlePlace<b>:</b>StartDate<b>:</b>EndDate<b>:</b>Nth]
```

- Each item is separated by a `:`. If no information is available, leave an empty item.
- The main title is designated as `*` as *TitleName*.

### Personal events

This sup-section is specific to **gwplus** format.

<pre>
<b>pevt</b> <i>PersonLastName PersonFirstName</i>[<b>.</b><i>Number</i>]
<i>OnePersonEvent</i> #(multiples)
<b>end pevt</b>
</pre>

Each *OnePersonEvent* has the following structure:

<pre>
<i>PersonEventName</i> [<i>EventDate</i>] [<b>#p</b> <i>EventPlace</i>] [<b>#s</b> <i>EventSource</i>]
[<b>wit</b> [<b>m</b>|<b>f</b>| ]<b>:</b> <i>Person</i>]
[<b>note</b> <i>Free text (no "_"!) until next <b>PersonEventName</b> or <b>end_pevt</b></i>]
</pre>

<pre>
<i>PersonEventNames:</i>
<b>#birt</b>  -> (Epers_Birth)
<b>#bapt</b>  -> (Epers_Baptism)
<b>#deat</b>  -> (Epers_Death)
<b>#buri</b>  -> (Epers_Burial)
<b>#crem</b>  -> (Epers_Cremation)
<b>#acco</b>  -> (Epers_Accomplishment)
<b>#acqu</b>  -> (Epers_Acquisition)
<b>#adhe</b>  -> (Epers_Adhesion)
<b>#bapl</b>  -> (Epers_BaptismLDS)
<b>#barm</b>  -> (Epers_BarMitzvah)
<b>#basm</b>  -> (Epers_BatMitzvah)
<b>#bles</b>  -> (Epers_Benediction)
<b>#cens</b>  -> (Epers_Recensement)
<b>#chgn</b>  -> (Epers_ChangeName)
<b>#circ</b>  -> (Epers_Circumcision)
<b>#conf</b>  -> (Epers_Confirmation)
<b>#conl</b>  -> (Epers_ConfirmationLDS)
<b>#degr</b>  -> (Epers_Diploma)
<b>#awar</b>  -> (Epers_Decoration)
<b>#demm</b>  -> (Epers_DemobilisationMilitaire)
<b>#dist</b>  -> (Epers_Distinction)
<b>#endl</b>  -> (Epers_Dotation)
<b>#dotl</b>  -> (Epers_DotationLDS)
<b>#educ</b>  -> (Epers_Education)
<b>#elec</b>  -> (Epers_Election)
<b>#emig</b>  -> (Epers_Emigration)
<b>#exco</b>  -> (Epers_Excommunication)
<b>#flkl</b>  -> (Epers_FamilyLinkLDS)
<b>#fcom</b>  -> (Epers_FirstCommunion)
<b>#fune</b>  -> (Epers_Funeral)
<b>#grad</b>  -> (Epers_Graduate)
<b>#hosp</b>  -> (Epers_Hospitalisation)
<b>#illn</b>  -> (Epers_Illness)
<b>#immi</b>  -> (Epers_Immigration)
<b>#lpas</b>  -> (Epers_ListePassenger)
<b>#mdis</b>  -> (Epers_MilitaryDistinction)
<b>#mpro</b>  -> (Epers_MilitaryPromotion)
<b>#mser</b>  -> (Epers_MilitaryService)
<b>#mobm</b>  -> (Epers_MobilisationMilitaire)
<b>#natu</b>  -> (Epers_Naturalisation)
<b>#occu</b>  -> (Epers_Occupation)
<b>#ordn</b>  -> (Epers_Ordination)
<b>#prop</b>  -> (Epers_Property)
<b>#cens</b>  -> (Epers_Recensement)
<b>#resi</b>  -> (Epers_Residence)
<b>#reti</b>  -> (Epers_Retired)
<b>#slgc</b>  -> (Epers_ScellentChildLDS)
<b>#slgp</b>  -> (Epers_ScellentParentLDS)
<b>#slgs</b>  -> (Epers_ScellentSpouseLDS)
<b>#vteb</b>  -> (Epers_VenteBien)
<b>#will</b>  -> (Epers_Will)
<b>#strng</b> -> (Epers_Name strng)
</pre>

## Notes

Notes are associated to one person and stored as free form text between `notes` and `end notes` tags:

<pre>
<b>notes</b> LastName FirstName[<b>.</b>Number]
<b>beg</b>
Notes go here in a totally free format
(HTML tags can be inserted here. See the -tags option for gwd and tags.txt file)
<b>end notes</b>
</pre>

## Relations

Relations associated with one person and are stored separately, as for notes. In the following list, all possible markers are mentioned when only one is typically used.

<pre>
<b>rel</b> LastName FirstName[<b>.</b>Number]
<b>beg</b>
<b>- adop:</b> AdoptiveFather <b>+</b> AdoptiveMother
<b>- adop fath:</b> AdoptiveFather
<b>- adop moth:</b> AdoptiveMother
<b>- reco:</b> RecognizingFather <b>+</b> RecognizingMother
<b>- reco fath:</b> RecognizingFather
<b>- reco moth:</b> RecognizingMother
<b>- cand:</b> CandidateFather <b>+</b> CandidateMother
<b>- cand fath:</b> CandidateFather
<b>- cand moth:</b> CandidateMother
<b>- godp:</b> GodFather <b>+</b> GodMother
<b>- godp fath:</b> GodFather
<b>- godp moth:</b> GodMother
<b>- fost:</b> FosterFather <b>+</b> FosterMother
<b>- fost fath:</b> FosterFather
<b>- fost moth:</b> FosterMother
<b>end</b>
</pre>

## Database notes

The DataBase Note is the text that appears when one clicks on the "Note de présentation" tag of the Welcome page.

<pre>
<b>notes-db</b>
<i>Free text starting with two spaces (including HTML and WiKi syntax formatting)</i>
<b>end notes-db</b>
</pre>

## Extended pages

Extended pages are pages referenced within persons notes using the WiKi syntax. The same syntax can be used within extended pages themselves.

<pre>
<b># extended page</b> <i>"PageName"</i> <b>used by:</b>
<b>#  - person</b> <i>"PersonFirstName[<b>.</b>Number] PersonLastName"</i> 	# multiple lines indicating usage by Person (two spaces before -)
<b>#  - extended page</b> <i>"PageName"</i>                  	        # or by other ExtendedPage
<b>page-ext</b> <i>PageName</i>
<i>Free text with two spaces at the beginning of each line.
Free text may contain HTML and WiKi formatting commands.
Continued free text</i>
<b>end page-ext</b>
</pre>

## Wizard pages

<pre>
<b>wizard-note</b> <i>Wizard_name</i>
<i>timestamp</i>                        # page creation date timestamp computed as the number of seconds since january 1st,1970 (unix epoch)
<i>Free text following WiKiText format describing the wizard and his activities.
Each line begins with two spaces.</i>
<b>end wizard-note</b>
</pre>

Each wizard may have a page describing his activities and his background. If the parameter is positionned to in the file, the welcome page will propose a link to a page showing all active wizard notes sorted in alphabetical order.

Each wizard can edit the content of his own page.
