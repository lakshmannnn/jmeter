Jmeter command to run via CLI


$ jmeter -n -t C:/Users/Lakshman/Desktop/perf/CCS-search-filters.jmx -l C:/Users/Lakshman/Desktop/perf/results.jtl -e -o C:/Users/Lakshman/Desktop/perf/report


C:/Users/Lakshman/Desktop/jmeter/apache-jmeter-5.6.3/apache-jmeter-5.6.3/bin/jmeter -n -t C:/Users/Lakshman/Desktop/perf/CCS-search-filters.jmx -l C:/Users/Lakshman/Desktop/perf/results.jtl -e -o C:/Users/Lakshman/Desktop/perf/report

-n: Non-GUI mode.
-t: Specifies the test plan file (CCS-search-filters.jmx).
-l: Specifies the output results file (results.jtl).
-e: Generates an HTML report.
-o: Specifies the report output directory (report).


https://grok.com/chat/1b6b5649-1e53-4e7d-b78e-874dde88ebac
refer attached file  and build seperate new jmx files for load,stress,endurance,spike test samples

Each JMX file for load,stress,endurance and spike tests is tailored for a specific type of performance test:

Load Test (CCS-search-filters-load.jmx): Simulates a typical user load with 50 concurrent users ramping up over 30 seconds, running 10 iterations to test the system under normal conditions.
Stress Test (CCS-search-filters-stress.jmx): Increases the load to 200 concurrent users ramping up over 60 seconds with 20 iterations to push the system to its limits and identify breaking points.
Endurance Test (CCS-search-filters-endurance.jmx): Uses 20 concurrent users running continuously for 24 hours (86400 seconds) to evaluate system stability over an extended period.
Spike Test (CCS-search-filters-spike.jmx): Simulates a sudden surge with 500 concurrent users ramping up in just 5 seconds for a short duration (300 seconds) to test how the system handles rapid load increases.
volume test JMX file:CCS-search-filters-volume.jmx  designed to simulate a high volume of search transactions over a sustained period. It uses 30 concurrent users ramping up over 60 seconds, with each user performing 100 search iterations, and the test runs for 1 hour (3600 seconds). This setup tests the system's ability to handle a large number of transactions, focusing on data processing and database performance under a moderate but consistent load. The core search functionality, including the WebDriverSampler and HTTPSamplerProxy, is retained from the original JMX file, with a ResultCollector to capture detailed performance metrics.

All files maintain the core search functionality from the original JMX, including the WebDriverSampler for browser-based search actions and the HTTPSamplerProxy for initial page load. The ResultCollector is included in each to capture detailed test results.

