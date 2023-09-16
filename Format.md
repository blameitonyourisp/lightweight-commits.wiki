With respect to general formatting, the commit title should have a maximum length of 50 characters, the body of the commit should be wrapped at 72 characters, references may overflow this limit if the link is longer, and each remaining line of the footer should have a maximum length of 72. See [this gist](https://gist.github.com/robertpainsi/b632364184e70900af4ab688decf6f53) for some discussion on standard formatting of git commits. See below for further details on the specific formats of each section of the commit.

### Title

`<noun-abbr><semver-flag><whitespace><summary>`

The title must have a maximum length of 50 characters, and should have the format shown in the code block immediately above. Please see below for details on each component:

1. `<noun-abbr>` - Three letter noun abbreviation describing the *type* of the *object* of a commit ([[see here|Title Nouns]])
2. `<semver-flag>` - Single character flag describing the impact a commit will have on the [semver](https://semver.org/) version number of a package ([[see here|Semver Flags]])
3. `<whitespace>` - Single space separating the summary
4. `<summary>` - Summary of commit in imperative mood, starting in uppercase, not ending with a ".", and leading with a verb describing the *type* of *changes* a commit makes. The summary should make sense as standalone sentence ([[see here|Summary Verbs]])

### Body

The body must be separated from the title by *one* (1) blank line. The body must be wrapped at 72 characters, and should be formed of named sections taking the following format:

1. Each named section must start with `<SECTION_NAME>: ` (ALL_CAPS_NAME-colon-space) *inline* with the first paragraph of that section
2. Each section must be separated from the next by a single blank line
3. Each section may itself be made up of multiple paragraphs, and may contain the following simple, human-readable markup [^4] (only four main markup features are used, all taken from standard [markdown syntax](https://www.markdownguide.org/basic-syntax), and comprising a minimum set of features required for writing succinct commits):
	1. Paragraphs separated by single blank lines
	2. Markdown style italic emphasis using single asterisks around a word/phrase to highlight it [^5]
	3. Markdown style lists nested to any required depth (starting with no padding)
		2. The ordered lists deliminator `<number>. ` (number-dot-space)
		3. The unordered list deliminator is `- ` (dash-space)
		4. List items spanning more than one line should have subsequent lines space-aligned with the start of the item text (*not* the list deliminator) of the line above
		5. List item text should start with a capital letter, but not end with a "."
	4. Markdown style references using caret notation
		1. Any link will be inserted using markdown references in order to prevent awkward line wrapping and/or the body of the commit having lines longer than 72 characters where long links are required
		2. Markdown references may also be used to provide additional text information/explanation which would otherwise clutter the body of the commit or adversely affect readability 
		3. To insert a reference in the body of the commit, use `[^<ref-name>]` (bracket-caret-name-bracket) inline with the text where the link/explanation would be placed
		4. To provide the footer reference for a given number, use `[^<ref-name>]: <reference>` (bracket-caret-name-bracket-colon-space-link) in the footer section ([[see here|Format#footer]])
		5. Use sequential numbers for the default `<ref-name>` (reference name), or alternatively use *unique* custom strings which identify/briefly describe the reference (do *not* use "see here" or other generic strings, as these will not be uniquely identifiable in the footer)

The body should contain some or all of the following named sections, describing changes in imperative mood prose consistent with the commit title (the named sections included in a given commit body should also follow the order listed below):

1. `WHAT` - Details of change(s) made in this commit
	1. Summarise changes in an expanded manner with respect to the title
	2. Compare new functionality with old functionality, especially where breaking changes have occurred
2. `WHY` - Motivations behind these changes and why they are required
3. `MIGRATION` - Provide migration notes for any breaking changes, these will later inform the update instructions written in the changelog
4. `OTHER` - Provide any other relevant details that do not fall under the above categories

The body should *not* explain the "how?" of the commit; this should either be self evident from the code, or should be reserved for source code comments or custom documentation.

[^4]: All of the markup which is suggested for use in the body of git commits is based on markdown, however it is strictly limited to those elements which are clearly human readable considering that git commits are only ever rendered as text when they are viewed, the commit body wraps at 72 characters, and lines in the commit message starting `#` are ignored. These considerations eliminate markup such as tables (which would likely be far too wide and unreadable), horizontal rules (which although readable will produce a lot of visual clutter in the git log), any markdown heading (since the line will be ignored by git), and most others. In any case, markup in a git commit should be limited as far as possible to ensure readability and simplicity, and any commit message that requires complicated markup should perhaps be split into multiple commits, or indicate that an update to other documentation is required.
[^5]: Note that consistent with maintaining simplicity and reducing visual clutter, markdown emphasis in the git commit body is limited to *only* single asterisk italic emphasis. Given that the git log will render all markup strictly as text, double asterisks for bold text will not be easily discernible from single asterisks for italic emphasis.

### Footer

The footer must be separated from the body of the commit by *one* (1) blank line. The footer should take the following format (note that where both footer sections are used, the [git trailers](https://git-scm.com/docs/git-interpret-trailers) *must* come second):

1. Optional reference section
	1. Each reference may either be a link reference or a text reference which expands on/explains a concept in the commit body
	2. Each reference must start on a new line, but must *not* be separated from the reference above by a blank line
	3. Text references must form *one* (1) paragraph formed of standard sentence(s), wrap at 72 characters, and end with a "."
	4. Link references must occupy *one* (1) line only, and may be longer than the 72 character limit if a long link is required
	5. For each reference of either type, follow the format `[^<ref-name>]: <reference>` (bracket-caret-name-bracket-colon-space-link)
	6. The default `<ref-name>` (reference name) is a set of sequential numbers
2. Blank line if both references *and* [git trailers](https://git-scm.com/docs/git-interpret-trailers) are used ([git trailers](https://git-scm.com/docs/git-interpret-trailers) must be separated from references by *one* (1) blank line for correct parsing)
3. Optional [git trailers](https://git-scm.com/docs/git-interpret-trailers) section (see below for details)

The end of the footer must be comprised only of a series of [git trailers](https://git-scm.com/docs/git-interpret-trailers), which must each be a maximum of 72 characters. Note that [git trailers](https://git-scm.com/docs/git-interpret-trailers) are key value pairs which may be parsed by git from the end of each commit, they should be formatted as follows:

1. Of the form `<key>: <value>` (key-colon-space-value)
2. Keys must be written in kebab-case (preferably lowercase)
3. Key and value must be separated by ": " (colon-space)
4. Value can be any string, but should be considered/written as an array of space separated values
5. Each trailer occupies one line only, with a maximum length of 72 characters (i.e. no multi-line trailers allowed) 
6. Trailers must follow each other directly without empty lines between them

Additionally, [git trailers](https://git-scm.com/docs/git-interpret-trailers) follow the [RFC 822 format](http://clweb.csa.iisc.ac.in/gaurav/np/rfcs/mailmime.html) for email headers. Strictly speaking this implies the usage of "Uppercase-Kebab-Case", obviously this is not a strict requirement, and for the lightweight commit format, "lowercase-kebab-case" for trailer keys is preferred simply for aesthetic reasons.

Trailers can be used for storing values including, but not limited to some of the following examples (the entire value of the trailer key value pair is parsed by git as string, and it is up to the user to interpret these strings as required):

1. `co-authored-by: <git-user>` 
2. `closes: <issue-id>` 
3. `scope: <path/to/module>`
4. `issues: array of related issue ids`

Most [git trailers](https://git-scm.com/docs/git-interpret-trailers) are used for automation processes such as closing issues. In order to [[parse git trailers|Changelog#parsing-git-trailers]], the value of each git trailer should follow a known and expected format (git trailer values can be any arbitrarily formatted string, although obviously this is pointless for the purposes of automation etc.). The expected format for a given trailer value will depend on the implementation of commit parsing/automation within your repository. For example the `co-authored-by: <git-user>` may be expected to have a value formatted as and email. In any case, it is recommended that when parsing [git trailers](https://git-scm.com/docs/git-interpret-trailers), the value is interpreted as an array generated form the string value of the trailer split on single whitespace characters. In this case git trailers with array-like values are possible, and in the edge cases where a full string is required, the original string can be recovered by joining the array.