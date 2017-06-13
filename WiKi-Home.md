
[![PB](./imgs/pb.jpg)](./imgs/pb.jpg)

# ML Security Application Firewall

This Wiki describes the efforts to develop efficient  AI/ML Firewall or  ML module for existing SIEM  

## Objective

The ML security should using already normalized logs/events, so that 
- Evaluate near realtime if event is triggered by intruder. The output can be probability coefficient.
- Collect a feedback from security operator(analyst) and re-evaluate (train) 
- Can look at history event and perform training of the ML core – ideal with as less as possible label data. The training can be do on the fly or in batch jobs
- Label data is gather mostly 
  - during the internal tests with the assumption that there are no intruders at this point. These logs are marked from the system, like today is testing on environment AB.
  - Honeypots – every serious application has honeypots that generate label data of attacks.
  - Security analyst feedback – every potential security event is shown to operator(s) that have ultimate decision if threat or not. (block or allow). This generate labeled data as well
  - external threat feeds from IP reputation service, etc
- Use multiple ML methods depending of the using company. The software will be used from universities, telcos etc with complicity different profile.
- Can have multiple mode of operation (realtime, fast, slow) 
  -  realtime - high speed and low precision 
   - 3 min result- fast and medium accuracy
   - 5h evaluation but hight precision
- Evaluation history and roll back - time machine for investigations
- Enrichment with external threat services. 
- Audit log 
- 4 Eyes principle, escalation processes. An alarm can not be just clicked alway

### Expected ideal case

- Module of well known existing solution that can be tuned by the local sec admin to protect the company. 
- Operator dashboard to click on events 
- API for easy integration in other tools
- Nice wiki documentation etc. 
- Admin stuff if not already there

## Out of Scope

- making everything from scratch 
- use already normalized logs
- developing honeypots
- developing testing tools for profile generation /label data/ 

## Status 

We are on the beginning so there is a lot to do. 

## What needs to be done 

### Technical tasks

Probably to following tasks:

1. Evaluation of the existing open SIEM and Log aggregation, like
	- [Apache Metron](https://cwiki.apache.org/confluence/display/METRON/Metron+Wiki)
	- [AlienVault OSSIM](https://www.alienvault.com/products/ossim)
	- [SieMonster](https://siemonster.com/) probably 
	- [Kibana](https://www.elastic.co/products/kibana)
	- others. I do not think we need to contribute to not open projects  

2. Questions: What we need to develop from scratch
	- Total Application, since since module to existing SIEM in not feasible 
	- Module 
	- Libs 
	- Partial Lib

3. Development stack
	- Language/s like Java, Pythons, GOLang etc
	- DB: Cassandra, Elastic search, etc
	- ML: Apache Spark, IO etc
	- MQ and others
	- Libs 

### Project business tasks

Here there are difference streams 

1. EU funded project evaluation
	- Know-how receiver - can be University. 
	- Industry interested company (letter of intent)
 
2. OpenSource community
	- Can we become Apache, OWASP project 
	- other

3. Partners and donors for Logs etc 
	- local telcos 
	- unis etc

4. Finalize strategist and committee

### Administrative

1. Get tractions of the community
	- talk to friends and colleges 
	- target personal contributors 

2. Find peers like universities and already existing organizations

3. Organize infrastructure 
	- github
 	- page 
	- channel

4. Work on documentation if needed

## Needed people 

We need at least one each 
	- data scientist
	- security engineer
	- developer 
	- beer and wine drinker 



**The security and ML are described in secdump.io **
