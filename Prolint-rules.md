### Summary of Prolint rules implemented in OE plugin for SonarQube

***

* :white_check_mark: Already implemented or will be implemented
* :grey_question: Not implemented, but might be
* :x: Not implemented (and will never be implemented)

*** 

| Prolint rule | SQ rule | Comments |
| -------- | -------- | :--------: |
| abbrevkwd | AbbreviatedKeywords | :white_check_mark: |
| abbrevtable | AbbreviatedTableName | :white_check_mark: |
| alertmessage | | :x: |
| allfinds | | :x: |
| andorparens | | :grey_question: |
| backslash | BackslashInString | :white_check_mark: |
| blocklabel | BlockLabel | :white_check_mark: |
| bufdbfunc | DefaultBufferUsage | :white_check_mark: |
| bufdbmeth | DefaultBufferUsage | :white_check_mark: |
| bufdbproc | DefaultBufferUsage | :white_check_mark: |
| colon-t | ColonTTrim | :white_check_mark: |
| compiler | | :x: | 
| contains | MatchingKeywords | :white_check_mark: |
| create | | :x: |
| dbtrigger | DisableTriggers | :white_check_mark: |
| defaultframe | | :grey_question: |
| defaultname | DefaultWidgetname | :white_check_mark: |
| do1 | | :x: |
| dotcomment | DotComment | :white_check_mark: |
| emptyblock | EmptyBlock | :white_check_mark: |
| endtype | EndType | :white_check_mark: |
| errortext | ReturnError | :white_check_mark: |
| findstate | | :white_check_mark: |
| findstate-tt | | :white_check_mark: |
| fnusage | | :grey_question: |
| fortranoper | AvoidFortranOperators / UseFortranOperators | :white_check_mark: |
| forwardparams | | :white_check_mark: |
| groupassign | | :white_check_mark: |
| i18nlength | I18NLength | :white_check_mark: |
| idiskeyword | | :white_check_mark: |
| ifindent |	 	 	 	 
| ifparens | | :white_check_mark: |
| inclowercase | | :x: |
| incslash | BackslashInIncludeFile | :white_check_mark: |
| leavemodal |  | :white_check_mark: |
| lexcolon |  | :white_check_mark: |
| matches | MatchingKeywords | :white_check_mark: |
| maxchar | LongStrings | :white_check_mark: |
| message |  | :white_check_mark: |
| messagetype | | :white_check_mark: |
| mustincludepcf | | :x: |
| nameconv | | :x: | 
| nestedfunc | | :white_check_mark: |
| nobrackets | | :white_check_mark: |
| nobreakby | | :white_check_mark: |
| nocomment | | :x: |
| noeffect | | :x: |
| noerror | FindNoError | :white_check_mark: |
| noglobaldefine | | :grey_question: |
| nohardcodeemail | | :x: |
| nolike | NoLike | :white_check_mark: |
| nolonglines | LongLines | :white_check_mark: |
| nonestinc | | :x: |
| nooutputto | | :x: |
| nopprsininclude | | :x: |
| noproparse | | :x: |
| noundo | NoUndo | :white_check_mark: |
| nowait | NoWait | :white_check_mark: |
| nowhere |  | :white_check_mark: |
| obsoletenodes | ObsoleteKeywords | :white_check_mark: |
| oflink | OfLink | :white_check_mark: |
| prolint |  | :x: |
| publicvar |  | :white_check_mark: |
| query |  | :x: |
| recid	 | ObsoleteNodes | :white_check_mark: |
| release | MatchingKeywords  | :white_check_mark: |
| runargs |  | :white_check_mark: |
| runasnotfound | | :x: |
| runname |  | :white_check_mark: |
| runnotfound |  | :x: |
| sepdbui |  | :white_check_mark: |
| sequence | MatchingKeywords | :white_check_mark: |
| shared |   | :x: |
| sharelock | ShareLock | :white_check_mark: |
| sortaccess | SortAccessAnalyzer | :white_check_mark: |
| strattrib | StringAttribute | :white_check_mark: |
| streamclose | | :white_check_mark: |
| substitute |  | :white_check_mark: |
| tablename | CompilerWarning | :white_check_mark: |
| tableusage | UnusedBuffer | :white_check_mark: |
| ttlock | | :white_check_mark: |
| ttnoindex | | :white_check_mark: |
| undoretry | | :white_check_mark: |
| uninproc | | :white_check_mark: |
| unquoted | | :x: |
| upcasepreproces | | :grey_question: |
| use-index | UseIndex | :white_check_mark: |
| usingpkg | UsingStars | :white_check_mark: |
| varusage | VariableUsage | :white_check_mark: |
| version | | :x: |
| weakchar | | :x: |
| when | | :grey_question: |
| where-cando |  | :white_check_mark: |
| where-udf |  | :white_check_mark: |
| wholeindex | WholeIndexAnalyzer | :white_check_mark: |
