Simply put, in LiturgiScript, a script instruction is any line in a configuration-script file.

Generally speaking, LiturgiScript will start from the beginning of any script file and process it one line at a time. LiturgiScript supports _conditional_ segments of code that are either processed or skipped over depending on whether certain conditions are met - but there is no system of looping or of moving backwards in code execution. This is because LiturgiScript is not a programming language, but a configuration language - and as such, complicating its implementation to allow such features was not justified.

That said, even though LiturgiScript can not _itself_ loop, it can run commands that invoke scripts in _other_ languages that _do_ loop (such as PERL).

In a Liturgiscript file, each line’s contents are divided by colons. The section of text between the first-two columns is the **directive** - which specifies what method is used to carry out the line’s instruction. If the directive is an empty string (whether it be because the line does not actually have any colons at all, or because the first two columns are one after another) then the line is inert. For this reason, beginning a line’s visible contents with two colons one after another is the convention for including comments in the script file.

Everything in the line after (but not-including) the second column is the **argument field** - which is the set of parameters passed to the method specified by the directive. Since the argument field begins after the second colon in the line, the first colon of the argument field is actually the third colon of the entire line - the second colon of the argument field is the fourth colon of the entire line - and so forth. <u>It is important to remember this when reading [[the description of what any particular directive does|LiturgiScript Directives]].</u>

Sometimes, the first argument or so to a directive might be subdirectives or other things that specify subordinate methods used by the directive methods - in which case the latter part of the the main directive’s argument field will become the subdirective’s argument field. Take, for example, the following instruction:

    :if:has:var:subfield:

In this case “has:var:subfield:” is the argument field passed to the “if” method and “has” is a subdirective
specifying a kind of condition that the “if” method might need to act upon. And the variable field passed to
the “has” subdirective will be “var:subfield:”.