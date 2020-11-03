# Brief information about the provided tools.

All tools are written in Java, and were tested against iTunes 9.0.3.
To launch, build a jar by using [Maven](http://maven.apache.org/guides/getting-started/maven-in-five-minutes.html): 

```
cd ./titl
mvn package
```

## org.kafsemo.titl

Run `java -cp ./titl-core/target/titl-core-0.3-SNAPSHOT.jar org.kafsemo.titl._command_`, for example:

```
java -cp ./titl-core/target/titl-core-0.3-SNAPSHOT.jar org.kafsemo.titl.ParseLibrary "C:\Users\Joseph\Music\iTunes\iTunes Library.itl"
```
### _command_

#### ParseLibrary

Usage: ParseLibrary <iTunes Library.itl>

To parse the whole library file. Fails as quickly as possibly on unknown structure.
If parse succeed, saves the unobfuscated contents in a new file in ./decrypted-file.

e.g.
```
ParseLibrary "C:\Users\Joseph\Music\iTunes\iTunes Library.itl"
```

## org.kafsemo.art

Run `java -cp ./titl-core/target/titl-core-0.3-SNAPSHOT.jar org.kafsemo.titl.art._command_`, for example:

```
java -cp ./titl-core/target/titl-core-0.3-SNAPSHOT.jar org.kafsemo.titl.art.ExtractArt "C:\Users\Joseph\Music\iTunes\iTunes Library.itl"
```
### _command_

#### ParseLibrary

Usage: ParseLibrary <iTunes Library.itl>

To parse the whole library file. Fails as quickly as possibly on unknown structure.
If parse succeed, saves the unobfuscated contents in a new file in ./decrypted-file.

e.g.
```
ParseLibrary "C:\Users\Joseph\Music\iTunes\iTunes Library.itl"
```

## org.kafsemo.titl.tools

Run `java -cp ./titl-core/target/titl-core-0.3-SNAPSHOT.jar org.kafsemo.titl.tools.Main _command_`, for example:

```
java -cp ./titl-core/target/titl-core-0.3-SNAPSHOT.jar org.kafsemo.titl.tools.Main ExportRatings "./titl-core/target/test-classes/Minimal iTunes 8.0.1 Library.itl"
```
### _command_

#### ArtworkWebPage

Usage: ArtworkWebPage <library.itl> <output-directory>

Generate a index.html file in <output-directory> order by Artwork. Make sure that folder `Album Artwork` is in the same folder with <library.itl>.

e.g.
```
# Make sure "C:\Users\Joseph\Music\iTunes\Album Artwork" exists.
ArtworkWebPage "C:\Users\Joseph\Music\iTunes\iTunes Library.itl" "C:\Users\Joseph\Desktop"
```

#### DecryptLibarary

Usage: DecryptLibarary <iTunes Library.itl> <output-directory>

Saves the unobfuscated contents in a new file named `decrypted-file` without parse whole itl libarary byte by byte.

e.g.
```
DecryptLibarary "C:\Users\Dealtz\Music\iTunes\iTunes Library.itl" "C:\Users\Dealtz\Desktop"
```

#### ExportAllRanges

Usage: ExportAllRanges <library.itl>

Extracts all ranges/blocks from an iTunes library that titl parsed as a text file.
Just for debug.

e.g.
```
ExportAllRanges "C:\Users\Dealtz\Music\iTunes\iTunes Library.itl"
```

#### ExportRatings

Usage: ExportRatings <iTunes Library.itl>

Extracts ratings from an iTunes library as a text file.

e.g.
```
ExportRatings "C:\Users\Joseph\Music\iTunes\iTunes Library.itl"
```

#### MoveMusic

Usage: MoveMusic [--use-urls] <iTunes library.itl> <source directory> <destination directory>

Modifies an iTunes library file to reflect a bulk move of music files from one directory to another.

e.g.
```
MoveMusic "C:\Users\Joseph\Music\iTunes\iTunes Library.itl" E:\mp3s "C:\Users\Joseph\Music\mp3s"
```

The `--use-urls` switch will convert tracks' URLs, rather than filenames. The default (filenames) works for me on Windows but a user reported that using URLs worked better for them.

#### ShowAllArtwork

Usage: ShowAllArtwork <iTunes directory>

Simple hack to flash up all local artwork as a collage.

e.g.
```
ShowAllArtwork "C:\Users\Joseph\Music\iTunes"
```
#### ShufflePlaylist

Usage: ShufflePlaylist <library_in.itl> <library_out.itl> <playlist>

A simple command-line tool to shuffle the items in a playlist.

e.g.
```
ShufflePlaylist "C:\Users\Lael Jones\Music\iTunes\iTunes Library.itl" "C:\Users\Lael Jones\Music\iTunes\iTunes Library Shuffled.itl" playlistName
```

## org.kafsemo.titl.rdf

Run `java -cp ./titl-rdf/target/titl-rdf-0.3-SNAPSHOT.jar org.kafsemo.titl.rdf._command_`, for example:

```
java -cp ./titl-rdf/target/titl-rdf-0.3-SNAPSHOT.jar org.kafsemo.titl.rdf.LibraryAsRdf >itunes.turtle "C:\Users\Joseph\Music\iTunes\iTunes Library.itl" "C:\Users\Joseph\output-itunes-art"
```

### _command_

#### LibraryAsRdf

In titl-rdf.

Usage: LibraryAsRdf <iTunes Library.itl> `[`artwork output directory`]`

Extracts track details and artwork as RDF with separate image files.

e.g.
```
LibraryAsRdf >itunes.turtle "C:\Users\Joseph\Music\iTunes\iTunes Library.itl" "C:\Users\Joseph\output-itunes-art"
```
