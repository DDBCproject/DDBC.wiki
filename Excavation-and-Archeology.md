In April 2018 soon after the Collusion [Commision](https://github.com/DDBCproject/DDBC/wiki/Commissions) for [DDBC](http://ddbc.io) was awarded, [Branger Briz](https://www.brangerbriz.com/ "Branger Briz") published 'Messages From The Mines' aka [MFTM](https://messagesfromthemines.brangerbriz.com/ "MFTM") which presents a searchable system of text messages embedded in Bitcoin transactions, block by block. 

### Agenda - Review of DDBC research process, sorting of messages, catagorisation of media. 18 Dec 2018 Meeting at MDR [[http://maydayrooms.org]] Attending ; Dermot Finn, Alexei Blinov, James Stevens.

### Update

We have now installed and activated a version on our development server which we are refactoring for DDBC use. It will list transaction messages excavated from the live Bitcoin blockchain with a report for each transaction, publishing the input and output blocks, script and OP returns as they were originally encoded.

 `in | out | script | op | op | op `

#1 display the schema of the underlying database 
#2 display set of key data mime types | plus transaction reference

MFTM will continue to be adapted to help us a recognise and sort file headers messages to reveal media data stored in the script and OP returns. This will also help identify multi transaction messages and other patterns of utilisation not otherwise mapped so far.

Some of the records in MFTM have been marked nffw - not fit for work. However we are proposing that all the material should be available for the archeology process and provide higher level toolset for classification and sorting.

The current version of [Block.sci (V 5.0)](https://github.com/citp/BlockSci) emerged about the same time and offers a huge improvement on previous methods available for us to examine blockchain records. The high technical spec required we review our plans for data processing and hosting which led us to seek and secure the fantastic server resource with [EX networks](https://www.exn.uk/) that they have kindly made available for us to work with, massively reducing the time overhead whilst warming their office!

In September, Block.Sci was installed on our server and initial test run of templates successfully completed! The how to make the most of this tool has yet to be explored and understood, it forms part of our work. We are tracking the authors progress whilst pushing on with our research.

Actions; 

Refactoring of MFTM for DDBC - As we develop alternative interfaces for the MTFM so we will adapt the fork of MFTM code and populate the revision with DDBC identity. 
[[https://serverfault.com/questions/70939/how-to-replace-a-text-string-in-multiple-files-in-linux ]]

Activation of public IP access to our ddbc [MFTM](https://46.30.12.248:8989/mftm-frontend/ "Messages from the Mines")

During the meeting we looked over the jupyter notebook examples in Block.Sci eg. executed test processes to list all the transactions fees over 100S. Dermot will pick up on this process and create a series of test scripts to start identifying key file headers and prepare for integration of successful scripts into a simple interface prototype to sort and sample outputs. The bulk of coming work will depend on development of these new vocabularies. 

We will pick up on earlier investigations of [Crypto Graffitti](https://www.cryptograffiti.info) and pick up on conversations with it's author [[https://github.com/1Hyena/cryptograffiti]] to incorporate the api for display graffitti messages alongside the MFTM and Block.Sci reports. 

Alexei will push on with this process we started that he already completed on earlier server. There is already an alternative view of the main interface page minus any graphics but which allows for examination of results of options via the js console. mftm-frontend/ddbc.html

Let's offer graffitti tokens to exhibition visitors so they can make a custom 'mark' in the Bitcoin Cash blockchain. /

Currently working toward search and sorting of the recovered messages. A [search](https://46.30.12.248:8989/datatables/) option is now available.
