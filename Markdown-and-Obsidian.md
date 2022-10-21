- Markdown is a text-to-HTML conversion tool for web writers. Markdown allows you to write using an easy-to-read, easy-to-write plain text format, then convert it to structurally valid XHTML (or HTML).

- Obsidian je (jedan od mnogih) markdown editora. Ovaj markdown editor deluje kul jer ima lep syntax highlighting i zgodne plaginove (doduse mnogi od plaginova dosta mase poentu kul je sve verovatno i bez njih, al jedan relativno popularan je za ljude sto mnogo rade sa tabelama u obsidianu zove se "Advanced Tables" (comunity plugin je)).

---
# Markdown Podsetnik 

## /1/ Naslovi
```markdown
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6
```
=> dobijes:
. . .
#### Heading 4
##### Heading 5
. . .

\* Ne bi radilo `#Heading` bez razmaka posle tarabe 

## /2/ Bold, Italic, Strikethrough
```markdown
Boldovano sa **Double Asterisks** ili __Double Underscores__.
Italic sa *ASTERISKS* or _UNDERSCORES_.
Boldovano Italic **_BoldItalic_**.
Strikethrough sa ~~Two tildes~~.
```
=> dobijes:
Boldovano sa **Double Asterisks** ili __Double Underscores__.
Italic sa *ASTERISKS* or _UNDERSCORES_.
Boldovano Italic **_BoldItalic_**.
Strikethrough sa ~~Two tildes~~.

## /3/ Novi red
```markdown
Posle prve linije dva spejsa.  
Sledeca linija.
```
=> dobijes:
Posle prve linije dva spejsa.  
Sledeca linija.

## /4/ Liste

### /4.1/ Ordered List
```markdown
1. First item
2. Second item
3. Third item
```
=> dobijes:
1. First item
2. Second item
3. Third item

### /4.2/ Unordered List
```markdown
- First item
- Second item
	- Item 2a  
	- Item 2b
- Third item

ili (isti rezultat):

* First item
* Second item
	* Item 2a  
	* Item 2b
* Third item
```
=> dobijes:
- First item
- Second item
	- Item 2a  
	- Item 2b
- Third item

### /4.3/ Task List
To create a taksk lsit start line with square brackets with an empty space.
To check the task replace the space between the bracket with "x".

```markdown
[x] Write the post
[ ] Update the website
[ ] Contact the user
```
=> dobijes:
[x] Write the post
[ ] Update the website
[ ] Contact the user

## /5/ Links
```markdown
[text linka sto vodi na google](https://www.google.com)
```
=> dobijes:
[text linka sto vodi na google](https://www.google.com)

## /6/ Images
```markdown
![text sto se prikaze ako fejluje load slike](https://makeawebsitehub.com/wp-content/uploads/2019/03/owl.png)

ili bez teksta za fail-safe:

![](https://makeawebsitehub.com/wp-content/uploads/2019/03/owl.png)
```
=> dobijes:

![text sto se prikaze ako fejluje load slike](https://makeawebsitehub.com/wp-content/uploads/2019/03/owl.pngD)

ili bez teksta:

![](https://makeawebsitehub.com/wp-content/uploads/2019/03/owl.png)

## /7/ Code Blocks

### /7.1/ Inline Code Block
```markdown
Inline `code` has `back-ticks around` it.
```
=>
Inline `code` has `back-ticks around` it.

### /7.2/ Blocks of Code
```javascript
var s = "JavaScript syntax highlighting";
alert(s);
```
ili
```python
s = "Python syntax highlighting"
print s
```
ili
```bash
git add .
```
ili
kojgod jezik samo ga napisi :)
ili
```
No language indicated, so no syntax highlighting. 
```
ili
```   
{
	"firstName": "John",
	"lastName": "Smith",
	"age": 25   
}   
```

\* I kod iz code-bloka mozes zgodno da kopiras klikom u desnom cosku.  

## /8/ Tabele
There must be at least 3 dashes separating each header cell.
The outer pipes (|) are optional, and you don't need to make the raw Markdown line up prettily.

```markdown
| Heading 1 | Heading 2 | Heading 3 |
|---|---|---|
| col1 | col2 | col3 |
| col1 | col2 | col3 |

```

 Heading 1 | Heading 2 | Heading 3 
---|---|---
 col1 | col2 | col3 
 col1 | col2 | col3 


## /9/ Citati
```markdown
As Kanye West said:  
> We're living the future so  
> the present is our past.
```
=> dobijes:

As Kanye West said:  
> We're living the future so  
> the present is our past.

## /10/ Stampanje Spec Znakova
Backlash znak ispred  spec znakova im daje escape da nisu spec znakovi :

\\ backslash  
\` backtick  
\* asterisk  
\_ underscore  
\{} curly braces  
\[] square brackets  
\() parentheses  
\# hash mark  
\+ plus sign  
\- minus sign (hyphen)  
\. dot  
\! exclamation mark

## /11/ Linija

``` markdown
---
```
=> dobijas:

---

## /12/ Highlight

```markdown
I need to highlight these ==very important words==.
```

I need to highlight these ==very important words==.

## /13/ Ostalo 
Footnote, Heading ID, Emoji.... see https://www.markdownguide.org/extended-syntax (or google)

---
# Obsidian Podsetnik 

Sacuvani markdown fajl je '.md' , koj neki program onda pretvara u HTML (odnosno u Obsidian-u read privju to radi vec konvertuje u HTML).

Obsidian koraci koriscenja:

1/ Kreiras novi "volt" ili postojeci folder otvoris sa Obsidianom i on skonta da treba da ga tretira kao svoj "volt" (automacki mu doda ".obsidian"  folder sa obsidian stvarcicama, nista drugo; obsidian  svakako vidi samo .md fajlove i podfoldere). 

2/ Za backup i sinhrnizaciju, jednostavno ko i sve druge fajlove/ foldere, na git (nista spec).

NTS: Verovatno najlaksa organizacija: Jedan big folder "myKnowHowVault" sa puno podfoldera i pod-pod foldera na teme kakogod hocu organizacija, i git sa GitHub private repo za version control i sinhronizaciju - time sve reseno.



Backlink test:

[[linkujemPrvoNaOvajDoc]]  
[[linkujemDrgoNaOvajDoc]]