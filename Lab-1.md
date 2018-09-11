# Lab 1: NLP and Word filtering on 10 unique publications abstracts #

Team 3: Sea Lions

Greg Brown

### Links ###

[Video](https://www.youtube.com/watch?v=ipuY-Lo5y8o)

[LabAssignment1.docx](https://github.com/toadSTL/CS5560GregBrownLabs/blob/master/Lab1/LabAssignment1.docx)

[Directory Including Output .txt Files](https://github.com/toadSTL/CS5560GregBrownLabs/tree/master/Lab1/Tutorial%203%20Source%20Code/SparkOpenIE_WordNET_LDA/data)

### Objectives ###

Obtain and report data statistics, basic NLP statistics (tokenization, lemmatization, ect), and statistics for word and medical word filtering.

### Code Explanation ###

Ideally the content of the abstracts would be read by the program and the outputs would be to .txt files, however in an effort to accomplish the task and report back the statistics, I manually feed in the content of the abstracts to the following line of the Main.java program from ICP2:

```Java
String text = "";//<--Paste text there
```
Thankfully the contents of the abstracts were conveniently available after providing the PubMed IDs of the relevant publications as inputs to the RESTClientGet.java program.
I added the following variables to this main program as well:

```Java
        int i = 0;
        int n = 0, nn = 0, nns = 0;
        String nStr = "", nnStr = "", nnsStr = "";
        int v = 0, vb = 0, vbd = 0, vbp = 0, vbz = 0, vbn = 0;
        String vStr = "", vbStr = "", vbdStr = "", vbpStr = "", vbzStr = "", vbnStr = "";
        int in = 0, to = 0, ex = 0;
        String inStr = "", toStr = "", exStr = "";
        int dt = 0, wdt = 0;
        String dtStr = "", wdtStr = "";
        int cc = 0, cd = 0;
        String ccStr = "", cdStr = "";
        int jj = 0, jjr = 0;
        String jjStr = "", jjrStr = "";
        int rb = 0, rbr = 0;
        String rbStr = "", rbrStr = "";
        int prp = 0;
        String prpStr = "", otherStr = "";
        int other = 0;
        int ner = 0;
        String nerStr = "";
```

These variables accumulate the desired statistics about the content of the abstracts in the following segments of code.  After we obtain the 'POS' String we manually identify it, increment the appropriate index and add the 'word' String (or in case of verbs and nouns the 'lemma' String) to the appropriate output String, e.g. in case of a noun with POS tag 'NN' increment n and nn and add the noun to nStr and nnSTR.

```Java
                if(pos.equals("NN")||pos.equals("NNS")){
                    n++;
                    nStr += lemma + "\t";
                    if(pos.equals("NN")){
                        nn++;
                        nnStr += word + "\t";
                    }
                    if(pos.equals("NNS")){
                        nns++;
                        nnsStr += word + "\t";
                    }
                }else if(pos.equals("VB")||pos.equals("VBD")||pos.equals("VBP")||pos.equals("VBZ")||pos.equals("VBN")){
                    v++;
                    vStr += lemma + "\t";
                    if(pos.equals("VB")){
                        vb++;
                        vbStr += word + "\t";
                    }
                    if(pos.equals("VBD")){
                        vbd++;
                        vbdStr += word + "\t";
                    }
                    if(pos.equals("VBP")){
                        vbp++;
                        vbpStr += word + "\t";
                    }
                    if(pos.equals("VBZ")){
                        vbz++;
                        vbzStr += word + "\t";
                    }
                    if(pos.equals("VBN")){
                        vbn++;
                        vbnStr += word + "\t";
                    }
                }else if(pos.equals("IN")){
                    in++;
                    inStr += word + "\t";
                }else if(pos.equals("TO")){
                    to++;
                    toStr += word + "\t";
                }else if(pos.equals("EX")){
                    ex++;
                    exStr += word + "\t";
                }else if(pos.equals("DT")){
                    dt++;
                    dtStr += word + "\t";
                }else if(pos.equals("WDT")){
                    wdt++;
                    wdtStr += word + "\t";
                }else if(pos.equals("CC")){
                    cc++;
                    ccStr += word + "\t";
                }else if(pos.equals("CD")){
                    cd++;
                    cdStr += word + "\t";
                }else if(pos.equals("JJ")){
                    jj++;
                    jjStr += word + "\t";
                }else if(pos.equals("JJR")){
                    jjr++;
                    jjrStr += word + "\t";
                }else if(pos.equals("RB")){
                    rb++;
                    rbStr += word + "\t";
                }else if(pos.equals("RBR")){
                    rbr++;
                    rbrStr += word + "\t";
                }else if(pos.equals("PRP")){
                    prp++;
                    prpStr += word + "\t";
                }else{
                    other++;
                    otherStr += word + "\t";
                }
```

And, once we get the Name Entity Resolution tag, if it is not blank, we increment ner and add the NER information to nerStr

```Java
if(!ne.equals("O")){
                    ner++;
                    nerStr += word + "-" + ne + "\t";
                }
```

Finally we print out the statistics and specifics:

```Java
System.out.println("\n\nWord Count: " + i + "\n" +
                        "Total Nouns: \t" + n + "\n" +
                        "Total Verbs: \t" + v + "\n" +
                        "NN: \t" + nn + "\n" +
                        "NNS: \t" + nns + "\n" +
                        "VB: \t" + vb + "\n" +
                        "VBD: \t" + vbd + "\n" +
                        "VBP: \t" + vbp + "\n" +
                        "VBZ: \t" + vbz + "\n" +
                        "VBN: \t" + vbn + "\n" +
                        "IN: \t" + in + "\n" +
                        "TO: \t" + to + "\n" +
                        "EX: \t" + ex + "\n" +
                        "DT: \t" + dt + "\n" +
                        "WDT: \t" + wdt + "\n" +
                        "CC: \t" + cc + "\n" +
                        "CD: \t" + cd + "\n" +
                        "JJ: \t" + jj + "\n" +
                        "JJR: \t" + jjr + "\n" +
                        "RB: \t" + rb + "\n" +
                        "RBR: \t" + rbr + "\n" +
                        "PRP: \t" + prp + "\n" +
                        "other: \t" + other + "\n" +
                        "NER: \t" + ner + "\n" +
                        "\n\n");
...
            System.out.println("Verbs: \t" + vStr);
            System.out.println("Nouns: \t" + nStr);
            System.out.println("NN: \t" + nnStr);
            System.out.println("NNS: \t" + nnsStr);
            System.out.println("VB: \t" + vbStr);
            System.out.println("VBD: \t" + vbdStr);
            System.out.println("VBP: \t" + vbpStr);
            System.out.println("VBZ: \t" + vbzStr);
            System.out.println("VBN: \t" + vbnStr);
            System.out.println("IN: \t" + inStr);
            System.out.println("TO: \t" + toStr);
            System.out.println("EX: \t" + exStr);
            System.out.println("DT: \t" + dtStr);
            System.out.println("WDT: \t" + wdtStr);
            System.out.println("CC: \t" + ccStr);
            System.out.println("CD: \t" + cdStr);
            System.out.println("JJ: \t" + jjStr);
            System.out.println("JJR: \t" + jjrStr);
            System.out.println("RB: \t" + rbStr);
            System.out.println("RBR: \t" + rbrStr);
            System.out.println("PRP: \t" + prpStr);
            System.out.println("OTHER: \t" + otherStr);
            System.out.println("Name Entity Recognition: \t" + nerStr);
```
Thus we have obtained most of our basic NLP statistics.

The statistics about the Triplets (i.e. remaining NLP statistics) and Synonyms (i.e. word filtering statistics) can be gotten from the output .txt files of SparkOpenIE.scala and WordNetSpark.scala respectively.  For further explanation see [ICP3](https://github.com/toadSTL/CS5560GregBrownICPSubmission/wiki/ICP3).

Finally there is the AnnotateText.java from the Bioportal_API project which will provide the medical word filtering statistics.  For the most part inputting the contents of the abstracts results in a very long list of entries of plausible matches for words from the abstracts from existing ontologies.  However this list terminates prematurely because of http response code 429 and because a null value is taken in from the ontology resulting in an error.  I attempted to fix these two issues by limiting the number of requests to the service per second (hence mitigating the 429 "to many requests" issue).  To do this I implemented a simple function I called 'testWait()'

```Java
public static void testWait(){
        final long INTERVAL = 100000000;
        long start = System.nanoTime();
        long end=0;
        do{
            end = System.nanoTime();
        }while(start + INTERVAL >= end);
    }
```
Calling this function before every requests results in at most 10 requests a second, which eliminates the 429 responses.
Notably this is a terrible strategy as this is an active wait function, but it worked in fixing the issue.  I would certainly like to make some attempt to find a better solution.

And to solve the issue of null response we can check if the response is null and skip it if it is:
```Java
 JsonNode classDetails = null;
            if(jsonToNode(get(annotation.get("annotatedClass").get("links").get("self").asText())) != null) {
                classDetails = jsonToNode(get(annotation.get("annotatedClass").get("links").get("self").asText()));
```
Notably I did not implement this fix throughout, so my program still terminated prematurely at the stage of receiving hierarchies, however the entities received is already in the thousands.

Thus through these programs we have obtained the desired statistics.  They are recorded in LabAssignment1.docx (in 'Links' above)

### Conclusion ###
Ultimately I would like to update the method of obtaining this information to automate the entry of the content of the abstracts as well as to output the desired statistics into one convenient location.  Nonetheless this Lab has shown how to go about many of the major Language Processing and Information Extraction which will be required to ultimately achieve a knowledge graph.

### References ###
Tutorial-II Source Code, ppt and lecture
Tutorial III Source Code, ppt, and lecture
Lab Assignment Guidelines, video, and in class discussion

### PubMed IDs ###
* 30196424
* 30196358
* 30194749
* 30193687
* 30191351
* 30191237
* 30190194
* 30184043
* 30181939
* 30180725