# PlantUML sources

Every UML diagram of the book, as text. Open a file in any PlantUML editor (or at plantuml.com), change it and render it again. Keep `style.iuml` in the same folder: every file includes it for the fonts and colours of the book.

| Files | What they are |
|---|---|
| `g01_usecase.puml` to `g12_erd.puml` | Short starter examples, one for each diagram type covered in the book, explained in Appendix G of the book. Copy one and adapt it to your project. |
| `chNN_fKK.puml` | The figures of the chapters (for example, `ch05_f07.puml` is the domain model of Chapter 5). The figure number in the book can differ from `KK`; the caption in the book names the diagram. |
| `appa_*.puml`, `appc_*.puml` | The figures of Appendices A and C. |
| `style.iuml` | The style file: colours, fonts and spacing. |

To render all of them on your computer: `java -jar plantuml.jar -tsvg *.puml` (needs Java and Graphviz).

Licence: CC BY-NC-SA 4.0, as the book.
