# Rules the optimizer must follow

Simplified from railway documents for a simulation. Rule numbers are our own.

## Safety rules: never break

1. **One train per block section.**
2. **No opposing trains** in a single-line section.
3. **Previous train fully arrived** before the next one is allowed.
4. **Free line at the next station** to receive the train.
5. **Enough time for the crossing** to be completed safely.
6. **Blocked line:** no normal train enters. Relief trains need special written authority.

## Operating rules: follow normally

7. **Priority order:** relief train going to a site, Rajdhani/Shatabdi, Mail/Express, ordinary passenger, goods.
8. **Goods before passenger only rarely**, if the delay is small and can be recovered.
9. **30-minute guide:** do not hold an on-time train longer than this for a single-line crossing.
10. **Continuing fault:** a train that cannot make up time generally gives way.
11. **Passenger train near its destination:** do not normally hold it for a train with a longer run left.
12. **Goods trains use free paths** between passenger trains.
13. **Crew duty:** normally 9 hours running and 11 hours in total.
14. **No last-minute changes** to a crossing decision unless unavoidable.

Build rules 1 to 7 and 9 first.

## Our own choices, not railway rules

The least-total-delay goal, the delay weights, the safety gap in minutes and the slow-running allowance.

## Six situations to test

1. A late express meets a goods train.
2. A fast train catches a slow one.
3. Two trains of equal priority meet.
4. The loop line is full.
5. A goods train is held again and again.
6. A train breaks down on the line.

## Sources

- [Western Railway Operating Manual, 2008](https://iritmold.indianrailways.gov.in/uploads/files/1680681319731-WR%20OPTG%20Manual.pdf): rules 4, 5 and 7 to 14
- [South Eastern Railway Operating Manual](https://iritmold.indianrailways.gov.in/uploads/files/1680681299913-SER-OPTG%20MANUAL.pdf): rules 5, 7, 9 to 11 and 14
- [General Rules for Dedicated Freight Corridor Railway, 2018](https://dfccil.com/images/uploads/img/DFCCIL_GR_OUQS.pdf): rules 1 to 4 and 6

Southern Railway's manual and the current Indian Railways General Rules have not been checked. Confirm the rules with a station master or section controller.
