# JPL - Java <-> SWI Prolog Interface

**NOTE:** This Wiki have been ported to [JPL Documentation Website](https://jpl7.org/). Please visit that site for the latest version.

----------------------------

JPL is a set of Java classes and C functions providing a **bidirectional interface between Java and Prolog**.  JPL uses the Java Native Interface (JNI) to connect to a Prolog engine through the Prolog Foreign Language Interface (FLI).  JPL is not a pure Java implementation of Prolog; it makes extensive use of native implementations of Prolog on supported platforms.  

In its current version, JPL supports the _embedding of a Prolog engine within the Java VM_ as well as the _embedding of a Java VM within Prolog_, so that, for example, one could take advantage of the rich class structure of the Java environment from within Prolog. 

JPL is designed in two layers, a low-level interface to the Prolog FLI and a high-level Java interface for the Java programmer who is not concerned with the details of the Prolog FLI.  The low-level interface is provided for C programmers who may wish to port their C implementations which use the FLI to Java with minimal fuss. The current version of JPL only works with [SWI-Prolog](http://www.swi-prolog.org/).

JPL has been integrated into the full [SWI-Prolog](http://www.swi-prolog.org/) distribution starting with version 5.4.x, including binaries for MS-Windows and a Linux RPM. Check an overview of its many [versions](Versions) and the overaching [ojectives](Objectives) of JPL.

## TABLE OF CONTENTS

1. Setup and Install
    * [General Notes](Installing-&-Using-JPL-in).
    * [Installing JPL in Linux](Installing-&-Using-JPL-in-Linux).
    * [Installing JPL in Windows](Installing-&-Using-JPL-in-Windows).
    * [Installing JPL in MacOs](Installing-&-Using-JPL-in-MacOs).
    * [Developing JPL](Developing-JPL): how to set-up a development install for JPL.
2. Guides and Tutorials:
    * [Getting Started: A Tutorial](Getting-Started---An-Example-Tutorial): a walkthrough how one would use JPL from Java.
3. To provide a dynamic, bidirectional, interface between SWI-Prolog and Java runtimes, JPL offers two APIs:
    * The [Java API](Java-API): this interface comprises public Java classes which support:
        * constructing Java representations of Prolog terms and queries;
        * calling queries within SWI-Prolog engines;
        * retrieving (as Java representations of Prolog terms) any bindings created by a call; 
    * The [Prolog API](Prolog-API): this interface comprises Prolog library predicates which support:
        * creating instances (objects) of Java classes (built-in and user-defined);
        * calling methods of Java objects (and static methods of classes), perhaps returning values or object references
        * getting and setting the values of fields of Java objects and classes.
4. Reference API doc:
    * [JavaDoc for Java API](https://jpl7.org/doc/index.html)
    * [Reference for Prolog API](http://www.swi-prolog.org/pldoc/doc_for?object=section%28%27packages/jpl.html%27%29): the reference doc for `library(jpl)`.
5. Specific Information:
    * [JPL Objectives](Objectives): explanation of the ovearching aims behind JPL.
    * [Version History](Versions): a short overview of the various versions of JPL since its creation.
    * [Types of Queries: One shot vs Iterative](Types-of-Queries---One-shot-vs-Iterative): reference of the main high-level interface offered to access Prolog from Java.
    * [Multi Threaded Queries](Multi-Threaded-Queries): how to use JPL with iterative queries and multi-threaded applications.
6. Applications: projects known where JPL has been used.



## LICENSE

JPL is released under the terms of the Simplified BSD License. See [LICENSE](https://github.com/ssardina-research/packages-jpl/blob/master/LICENSE) file.