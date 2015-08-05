The webPLM project grants a web interface to [the PLM](https://github.com/BuggleInc/PLM). Here you can find a tutorial on how to translate this new interface. 

### WebPLM's content

WebPLM being an UI, the content to translate is limited to:
- The menu items.
- The buttons' and forms' labels.
- The pages' titles.
- The notifications.

However, some content is NOT from **webPLM** but is provided by the **PLM** itself, like:
- The lessons' descriptions.
- The exercises' instructions.
- The execution result.
- The worlds' APIs.

If you need to change one of these items, you should look at [the PLM documentation](https://github.com/BuggleInc/PLM/wiki/Working-on-translations) instead.

## Interface's Translation Quick Guide

To translate the interface, we use [angular-gettext](https://angular-gettext.rocketeer.be/). You can find all its documentation on the website but here is a quick guide for translators:

- Fork and clone the git repository on your machine.
- In the repository, enter the command ```npm install ```.
- On need, add your language to the webPLM interface ([how?](Working-on-translations#translating-the-interface-to-a-new-language)).
- Edit the file ```po/<yourlang>.po``` ([with which editor?](Working-on-translations#how-should-i-edit-that-po-file)).
- (If you find a typo, fix it (in the HTML/JS source files, NOT in the msgid of the po file) or report it -- [how?](Working-on-translations#i-found-a-typo)).
- Run ```grunt gettext-update``` from the main directory so that your work is integrated to webPLM.
- Test your translations in the interface.
- Commit your po file.
- Open github pull requests when you have some progress to send. Don't wait for
  the full completion of your translation to share it, but send it every once in a while.
  "Release soon, Release often" is one of the most important saying in the open source world.

### How should I edit that po file?

I personally use poedit for that, but others tools are listed on the
[Gettext](http://en.wikipedia.org/wiki/Gettext) and the
[Computer-assisted translation](http://en.wikipedia.org/wiki/Computer-assisted_translation)
wikipedia articles.

If you edit directly the file, you should only edit the msgstr strings. 
NEVER edit the msgids, or your changes will be lost when the file gets updated.

### I found a typo!

As a translator, you will probably find some typos or unclear
sentences in the English text. We need to hear from it to fix it!
Simply note that each time we improve the English text, every
translations have to be updated to reflect it. As a result, the kind
of changes that we prefer are either fixing little typos (it must be
done) or bold sentences rewriting, but not fiddling around.

Marginally improving the text to make it less bad is marginally
helping us: it's still not good for the student, and it put an extra
burden on your fellow translators for other languages. _Don't make it
less bad, make it good!_ Even if you have to change the text a lot for
that!

In practice, directly change the html file containing the english
text. Do *not* edit the ```template.pot``` file nor the msgids of your po file, 
or your changes will be overwritten by the next run of **angular-gettext**.

If you don't want to do the change yourself, or if you are not sure of
what the correct fix would be, just open a new issue on the bug
tracker, and we'll fix it for you.

### Translating the interface to a new language

- Add the language in ```/conf/application.conf``` file as indicated [here](https://www.playframework.com/documentation/2.3.x/ScalaI18N#Specifying-languages-supported-by-your-application).
- Create a new file ```/po/<yourlang>.po```
- Initialize the new catalog using ```/po/template.pot```