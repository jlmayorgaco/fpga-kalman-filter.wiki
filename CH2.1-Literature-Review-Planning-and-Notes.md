# Literature Review Methodology

## 0. Describe the Context of Your Research

The research on FPGA-based Kalman filters is situated at the intersection of **signal processing**, **control theory**, and **hardware design**. Previous studies have demonstrated the potential of Kalman filters in various applications, from aerospace to finance, due to their ability to provide optimal state estimates in noisy environments. FPGAs, known for their parallel processing capabilities and reconfigurability, present a promising platform for implementing these filters. However, existing studies often focus on either **software-based implementations** or specific applications without thoroughly exploring the integration of Kalman filters on FPGAs for real-time, high-performance applications such as quadcopter navigation and power electronics.

### Frequency Estimation in Microgrids: Advanced Techniques and Implementations

####  What is the problem ?

Microgrids play a crucial role in modern power distribution by offering localized, resilient power solutions that can disconnect from the main grid during disturbances. Effective frequency estimation within microgrids is essential for maintaining stability, optimizing power distribution, and safeguarding against potential disruptions. The frequency of the electrical grid serves as a vital indicator of its operational health, influencing decisions related to power generation, consumption, and grid synchronization.

Frequency estimation in electrical systems is crucial for maintaining stability and efficiency in power grids, including microgrids and distributed generation setups. The primary challenge lies in accurately determining the frequency of alternating current (AC) signals amidst varying conditions such as load changes, grid disturbances, and noise. This estimation is vital for synchronizing power generation and consumption, triggering protective measures during abnormalities, and ensuring grid reliability.

Various methods are employed for frequency estimation, ranging from simple zero-crossing detection to complex algorithms like Kalman filters and FFT. Each method balances speed, accuracy, and computational efficiency differently, catering to specific application needs. Researchers and engineers continually refine these methods to improve accuracy and adaptability to evolving grid environments.

Applications span from traditional power grids to emerging microgrids and renewable energy systems where frequency stability directly impacts operational efficiency and reliability. Despite advancements, challenges such as noise interference, computational overhead, and real-time processing constraints remain areas of active research and development.


## Why Is Important to Research This? 

Microgrids and distributed generation systems often face frequency stability issues due to several key factors [NOTE::Include references for each one]:

**Variable Generation Sources**: Microgrids incorporate renewable energy sources like _solar_ and _wind_, which generate power _intermittently_ depending on weather conditions. This variability can lead to fluctuations in power supply, impacting frequency stability.

**Limited Inertia**: Traditional power grids rely on large rotating generators for inertia, which helps stabilize frequency variations. In microgrids with distributed generation, there is less inertia due to smaller-scale and non-rotating generation sources, making frequency control more challenging.

**Islanding Operation**: Microgrids can operate independently from the main grid during disturbances or outages ("islanding"). However, managing frequency stability in islanded mode without direct grid support presents additional complexities. AKA Less support from grid inertia on frequency and relaying only on robust control

**Grid Interconnection Challenges**: When interconnected with the main grid, microgrids must _synchronize_ their frequency with the larger network. Variations in generation or load within the microgrid can create frequency deviations that need to be managed to maintain stability.

## Why Is Important Now?

The issues with frequency stability in microgrids are becoming more prominent now due to the increasing adoption of renewable energy sources and the decentralization of power generation [NOTE::Include some references]. As societies move towards sustainability and resilience, microgrids offer localized solutions but also _bring forth unique challenges in maintaining stable frequency operations_ [NOTE::Find reference and list the challenges].

NOTE::Add table with advantages and disavtanges

## How to Solve This Issues / Address this Challenges?

To address frequency stability issues in microgrids and distributed generation:

**Advanced Control Algorithms**: Implement sophisticated control algorithms such as predictive controllers or adaptive frequency regulation strategies tailored to the characteristics of distributed generation.

**Energy Storage Integration**: Integrate energy storage systems (e.g., batteries) to buffer fluctuations in generation and load, providing fast-response frequency regulation.

**Smart Grid Technologies**: Deploy smart grid technologies including real-time monitoring, communication-enabled devices, and automated control systems to enhance frequency management and coordination.

**Hybrid Power Systems**: Combine renewable energy sources with conventional generation or storage systems in hybrid configurations to leverage complementary strengths and improve overall frequency stability.

**Regulatory Frameworks**: Develop supportive regulatory frameworks that incentivize grid operators and stakeholders to invest in technologies and practices that enhance frequency stability in microgrids.


## The Problem of Frequency Estimation 

Accurately estimating the frequency of an alternating current (AC) signal in a microgrid is pivotal for several operational aspects:

- **Stability Control:** Ensuring stable operation by balancing supply and demand in real-time.
- **Synchronization**: Coordinating with the main grid or other microgrids during grid-connected modes.
- **Protection**: Triggering protective measures in response to frequency deviations that could indicate potential grid instability.
- **Load Shedding**: Implementing controlled load shedding to prevent cascading failures and blackouts.


## 1. Formulate the Research Questions (RQs)

- **RQ1:** What are the advantages and disadvantages of FPGA-based implementations of Kalman filters vs software implementations?
- **RQ2:** What are the trends in FPGA-based implementations of Kalman Filters in academics?
- **RQ3:** How can FPGA-based implementations of Kalman filters, using VHDL, improve the performance and accuracy of IMU sensor fusion for quadcopters and prediction in power electronics?
- **RQ4:** What are the latest advancements in implementing Kalman filters on FPGAs?
- **RQ5:** How do FPGA-based Kalman filters compare with software-based implementations in terms of performance, power consumption, and resource utilization?
- **RQ6:** What are the current methodologies for IMU sensor fusion using Kalman filters in quadcopters?
- **RQ7:** What are the challenges and solutions in predicting power electronics parameters using Kalman filters?
- **RQ8:** What optimizations and innovations have been proposed to improve the efficiency of Kalman filters on FPGAs?


###
####