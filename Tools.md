# Brief information about the provided tools.

All tools are written in Java, and were tested against iTunes 9.0.3.
To launch, build a jar by using [Maven](http://maven.apache.org/guides/getting-started/maven-in-five-minutes.html):

```
cd ./titl
mvn package
```

## org.kafsemo.titl

Run `java -cp ./titl-core/target/titl-core-0.3-SNAPSHOT.jar org.kafsemo.titl._command`, for example:

```
java -cp ./titl-core/target/titl-core-0.3-SNAPSHOT.jar org.kafsemo.titl.ParseLibrary "C:\Users\Joseph\Music\iTunes\iTunes Library.itl"
```
### _command

#### ParseLibrary

Usage: ParseLibrary &#60;iTunes Library.itl&#62;

To parse the whole library file. Fails as quickly as possibly on unknown structure.
If parse succeed, saves the unobfuscated contents in a new file in ./decrypted-file.

e.g.
```
ParseLibrary "C:\Users\Joseph\Music\iTunes\iTunes Library.itl"
```

## org.kafsemo.art

Run `java -cp ./titl-core/target/titl-core-0.3-SNAPSHOT.jar org.kafsemo.titl.art._command`, for example:

```
java -cp ./titl-core/target/titl-core-0.3-SNAPSHOT.jar org.kafsemo.titl.art.ExtractArt "/tmp/sample.itc2" "./ExtractedArt"
```
### _command

#### ExtractArt

Usage: ExtractArt &#60;itunes_itc_fil.itc2&#62; &#60;output-directory&#62;

To extract image data from an .itc2 file.
Minimal implementation using notes from [this article](http://www.falsecognate.org/2007/01/deciphering_the_itunes_itc_fil/)

e.g.
```
ExtractArt "/tmp/sample.itc2" "./ExtractedArt"
```

## org.kafsemo.titl.tools

Run `java -cp ./titl-core/target/titl-core-0.3-SNAPSHOT.jar org.kafsemo.titl.tools.Main _command`, for example:

```
java -cp ./titl-core/target/titl-core-0.3-SNAPSHOT.jar org.kafsemo.titl.tools.Main ExportRatings "./titl-core/target/test-classes/Minimal iTunes 8.0.1 Library.itl"
```
### _command

#### ArtworkWebPage

Usage: ArtworkWebPage &#60;library.itl&#62; &#60;output-directory&#62;

Generate a index.html file in &#60;output-directory&#62; order by Artwork. Make sure that folder `Album Artwork` is in the same folder with `<library.itl>`.

e.g.
```
# Make sure "C:\Users\Joseph\Music\iTunes\Album Artwork" exists.
ArtworkWebPage "C:\Users\Joseph\Music\iTunes\iTunes Library.itl" "C:\Users\Joseph\Desktop"
```

#### DecryptLibarary

Usage: DecryptLibarary &#60;iTunes Library.itl&#62; &#60;output-directory&#62;

Saves the unobfuscated contents in a new file named `decrypted-file` without parse whole itl libarary byte by byte.

e.g.
```
DecryptLibarary "C:\Users\Dealtz\Music\iTunes\iTunes Library.itl" "C:\Users\Dealtz\Desktop"
```

#### ExportAllRanges

Usage: ExportAllRanges &#60;library.itl&#62;

Extracts all ranges/blocks from an iTunes library that titl parsed as a text file.
Just for debug.

e.g.
```
ExportAllRanges "C:\Users\Dealtz\Music\iTunes\iTunes Library.itl"
```

#### ExportRatings

Usage: ExportRatings &#60;iTunes Library.itl&#62;

Extracts ratings from an iTunes library as a text file.

e.g.
```
ExportRatings "C:\Users\Joseph\Music\iTunes\iTunes Library.itl"
```

#### MoveMusic

Usage: MoveMusic [--use-urls] &#60;iTunes library.itl&#62; &#60;source directory&#62; &#60;destination directory&#62;

Modifies an iTunes library file to reflect a bulk move of music files from one directory to another.

e.g.
```
MoveMusic "C:\Users\Joseph\Music\iTunes\iTunes Library.itl" E:\mp3s "C:\Users\Joseph\Music\mp3s"
```

The `--use-urls` switch will convert tracks' URLs, rather than filenames. The default (filenames) works for me on Windows but a user reported that using URLs worked better for them.

#### ShowAllArtwork

Usage: ShowAllArtwork &#60;iTunes directory&#62;

Simple hack to flash up all local artwork as a collage.

e.g.
```
ShowAllArtwork "C:\Users\Joseph\Music\iTunes"
```
#### ShufflePlaylist

Usage: ShufflePlaylist &#60;library_in.itl&#62; &#60;library_out.itl&#62; &#60;playlist&#62;

A simple command-line tool to shuffle the items in a playlist.

e.g.
```
ShufflePlaylist "C:\Users\Lael Jones\Music\iTunes\iTunes Library.itl" "C:\Users\Lael Jones\Music\iTunes\iTunes Library Shuffled.itl" playlistName
```

## org.kafsemo.titl.rdf

Run `java -cp ./titl-rdf/target/titl-rdf-0.3-SNAPSHOT.jar org.kafsemo.titl.rdf._command`, for example:

```
java -cp ./titl-rdf/target/titl-rdf-0.3-SNAPSHOT.jar org.kafsemo.titl.rdf.LibraryAsRdf >itunes.turtle "C:\Users\Joseph\Music\iTunes\iTunes Library.itl" "C:\Users\Joseph\output-itunes-art"
```

### _command

#### LibraryAsRdf

In titl-rdf.

Usage: LibraryAsRdf &#60;iTunes Library.itl&#62; \[artwork output directory\]

Extracts track details and artwork as RDF with separate image files.

e.g.
```
LibraryAsRdf >itunes.turtle "C:\Users\Joseph\Music\iTunes\iTunes Library.itl" "C:\Users\Joseph\output-itunes-art"
```
