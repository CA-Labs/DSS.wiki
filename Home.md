4. After the user selects the list of risks, it provides the likelihood and consequence of each risk as follows:
 * The user supplies the value of likelihood _l_ that is a number between 1 to 5 where the numeric value represents the following:
 * Rare - 1
 * Unlikely - 2
 * Possible - 3
 * Likely - 4
 * Certain - 5
 * In case the user cannot estimate the likelihood of occurance of a risk, it can specify 'DONT KNOW'. The DSS estimates likelihood value based on its own experience.
 * The user supplies the value of consequence _c_ that is a number between 1 to 5 where the numeric value represents the following:
 * Insignificant - 1
 * Minor - 2
 * Moderate - 3
 * Major - 4 
 * Catastrophic - 5 
5. The _l_ and _c_ values of each risk is processed to compute a risk value, _r_ as follows:
The _l_ and _c_ values of each risk is processed to compute a risk value, _r_ as follows:


 $$y = l \times c $$ 
 
 $$r = max - \frac{max-1}{10}\times{y}$$
 
 where $ y \in (1,25)$ , $ r \in (1,10)$ and $max = 25$.