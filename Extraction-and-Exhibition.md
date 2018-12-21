18 Dec 2018 Meeting at MDR [[http://maydayrooms.org]] 
Dermot Finn, Alexei Blinov, James Stevens

**Agenda 
Review of DDBC development process and preparation of materials for exhibition

DDBC is researching the raw archeological material of the Bitcoin Blockchain transaction records.

status ; 
Our fork of MFTM aka [Messages From The Mines](https://messagesfromthemines.brangerbriz.com/ "MFTM") has now been installed and is running successfully at [[https://46.30.12.248:8989/mftm-frontend/]] - 

All the services and systems run on a server sponsored by EX Networks Limited. host mftm.ddbc.io on 46.30.12.248

The current purple interface will be refactored to display a set of lists presenting transaction data recovered from the live block scraping process. We will show an expanded report for each transaction listing the input and output blocks, script and OP returns.

 in | out | script | op | op | op 

view one; display the schema of the underlying database 
view two; display set of key data mime types | plus transaction reference
suggesting a carousel slider to switch between mime types for screen display?

We are looking for recognisable file headers in transactions to reveal media data stored in the script and OP returns. This will also help identify multi transaction media and other patterns of utilisation.

Some of the records in MFTM have been marked nffw - not fit for work. However we are not abiding by their classifications so will include everything discovered and provide classification tags to help sort discoveries.

Block.sci has also been installed and initial test run of templates successful! The how to make the most of this tool has yet to be explored. It satisfies many issues raised by the German development group on their initial work, as also used by MFTM. Firstly it makes great use of the fantastic server resource that EX networks have made available for us to work on, reducing the time each search routine to 1/100  

Actions; 

Refactoring of MFTM for DDBC - As we develop alternative interfaces for the MTFM so we will adapt our fork of their code and therefore take ownership of the revision with our own identity. 
https://serverfault.com/questions/70939/how-to-replace-a-text-string-in-multiple-files-in-linux 

Activation of public IP access to our ddbc mftm - done [[https://46.30.12.248:8989/mftm-frontend/]]

Today we looked over the jupyter notebook examples in Block.Sci eg. executed test processes to list all the transactions fees over 100S. Dermot will pick up on this process and create a series of test scripts to start identifying key file headers and prepare for integration of successful scripts into a simple interface prototype to sort and sample outputs. The bulk of coming work will depend on development of these new vocabularies. 

Crypto Graffitti - [[https://www.cryptograffiti.info/]] [[https://github.com/1Hyena/cryptograffiti]]
We also intend to incorporate the api to add display the graffitti to selections at the exhibition totem. So lets install it! Alexei will push on with this process we started that he already completed on earlier server. Let's offer graffitti tokens to exhibition visitors so they can make a graffitti mark there as well. 



