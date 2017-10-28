With growing need and popularity of AI, crawling data from web and summarizing the data based on business requirement is a one of the most common problems now a days many people has to deal with. The problem becomes more challenging when the data-sources can be any website or large set of websites as providing a generic solution which suffice such business requirement is very difficult.

                I have been dealing with such problems from last couple of years and recently I tried an approach which I found is a very reliable, easy to maintain, robust and optimized.

The approach is 3M approach where 3M’s mean following:

**M**: Microservice

**M**: Message Queue

**M**: Multithreading

**Microservice:**

Microservice approach I used for separation of concern. I segregated the AI algorithms and business logics from engineering works so that it will be easy to maintain the application by the team. There are 2 main reasons behind the segregation:-

Usually data scientist and ML researchers are good in AI works but not that good in engineering works and vice versa with the product engineers.
For most of the Data scientists and ML researchers the favourable programming language is Python as it contains huge list of libraries for AI and pretty easy compared to other programming languages. On the other side, for enterprise server side applications, java is most preferable as it has very robust and powerful frameworks like Spring, hibernate, etc. which have plenty of features which makes developers job easy and simple.

**Message Queue:**

Data crawling from web is tedious and unreliable process as almost each website is different from any other website. The time consumed in crawling data from one website to another also varies significantly and it depends on many factors. To make this process reliable I used RabbitMQ to queue the requests and process asynchronously. This approach helped in processing the request in controlled way and it helped user not to wait while request is to be processed or being processed.

**Multithreading:**

 Multithreading is used in the application for parallel processing of the request queued in the message queue. I used a thread-pool of max size 30. MessageQ listener keeps on observing the messageQ and it calls thread-manager which starts a thread whenever it is available in the pool.


The entire application is divided into 3 components mentioned below along with technologies used into them:-               

**Advisor-app:** Java, Spring Boot, Spring Data, MySQL, MongoDB

**Advisor-Msg:** Spring Boot, RabbitMQ

**Advisor-AI:** Python, Django, NLP, NER, various AI algorithms


