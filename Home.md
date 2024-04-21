Welcome to the 5G-UAV-Emulation-Framework wiki!
# Master Thesis on 5G Emulation for UAV Services

<aside>
💡 An Emulation Framework for 5G Performance Analysis: Use Case Focused on UAV Service

</aside>

The advent of fifth-generation (5G) wireless technology introduces a paradigm shift in connectivity, offering high data rates, reduced latency, and increased capacity. This thesis explores the integration of 5G with Unmanned Aerial Vehicles (UAVs), a union that promises to significantly enhance UAV services through improved communication capabilities. Despite the potential, a gap exists in dedicated frameworks for evaluating 5G's impact on UAV applications, particularly in areas like network slicing, Quality of Service (QoS), and Software Defined Networking (SDN).

Addressing this gap, this research proposes a 5G emulation framework that combines the strengths of ns-3 with 5G LENA and Mininet-WiFi, aimed at simulating a 5G network environment tailored for UAV services. Through this integrated framework, the study seeks to shed light on how various 5G features influence UAV operations, contributing to the advancement of UAV services powered by 5G technology.

[**Literature Review**](Master%20Thesis%20on%205G%20Emulation%20for%20UAV%20Services%205a9620531dcf4b50a1bd86f28ce30547/Literature%20Review%2036960e50c6f14551a7f1a3621ba159e8.md)

[**Feasibility and Integration Challenges**](Master%20Thesis%20on%205G%20Emulation%20for%20UAV%20Services%205a9620531dcf4b50a1bd86f28ce30547/Feasibility%20and%20Integration%20Challenges%20c7b1e78ef0a340e290a62089600639d6.md)

# Plan of Approach

- **1.    Review and Finalize Your Research Objectives**
    - **Revisit the Goals**: Ensure your objectives align with your thesis statement: developing a 5G emulation framework for UAV services, focusing on SDN, network slicing, QoS, and UAV-specific features.
    - **Identify Key Features**: Confirm which features are most critical for your framework (e.g., support for network slicing, QoS management).
- **2.    Setup Your Development Environment**
    - **Software and Tools**: Set up necessary software like ns-3 with 5G LENA, Mininet-WiFi, and potentially FlowVisor for network slicing.
    - **Hardware Requirements**: Ensure you have the hardware capable of running these simulations, considering processing power and memory.
- **3.**    **Deep Dive into Existing Frameworks**
    - **Understand ns-3 and 5G LENA**: Study their capabilities, especially in terms of 5G emulation.
    - **Explore Mininet-WiFi**: Understand its capabilities in simulating network environments, particularly for UAV use cases.
    - **Integration Knowledge**: Learn how these tools can be integrated effectively, keeping in mind the difference in programming languages (Python for Mininet and C++ for ns-3).
- **4.    Start with a Basic Simulation**
    - **Simple Network Setup**: Create a basic network setup using ns-3 and Mininet-WiFi.
    - **Test Basic Features**: Run simple tests to understand how the simulation behaves and to verify the setup.
- **5.    Incrementally Add Complexity**
    - **Introduce 5G Features**: Gradually add 5G features like QoS and network slicing to your simulations.
    - **UAV-Specific Scenarios**: Start simulating UAV-specific scenarios, ensuring that the 5G features are behaving as expected.
- **6.    Develop and Test UAV-Specific Features**
    - **Custom Development**: Based on your study, start adding UAV-specific features into the framework.
    - **Continuous Testing**: Regularly test these features for performance and accuracy.
- **7.    Integration and Advanced Testing**
    - **Integrate Components**: Fully integrate ns-3, 5G LENA, and Mininet-WiFi.
    - **Advanced Scenarios**: Test with more complex scenarios, including diverse UAV applications like surveillance and delivery.
    - **Performance Analysis**: Analyze the performance of your framework under different conditions.
- **8.    Documentation and Iteration**
    - **Document Everything**: Keep detailed records of your configurations, tests, and findings.
    - **Iterate Based on Results**: Use the test results to refine your framework.
- **9.    Peer Review and Feedback**
    - **Seek Feedback**: Present your framework to peers or advisors for feedback.
    - **Implement Suggestions**: Use the feedback to make further improvements.
- **10.   Final Testing and Validation**
    - **Comprehensive Testing**: Ensure all features are working as expected.
    - **Validation Against Objectives**: Validate your framework against your initial research objectives.
- **11.    Writing Your Thesis**
    - **Compile Your Findings**: Start drafting your thesis, incorporating your methodology, tests, results, and analysis.
    - **Alignment with Research Question**: Ensure your thesis clearly answers your research question.

---

# Code Blocks

In the following sections, we explore the technical backbone of this thesis. Detailed subpages will guide you through:

- **[Software Installation](Master%20Thesis%20on%205G%20Emulation%20for%20UAV%20Services%205a9620531dcf4b50a1bd86f28ce30547/Software%20Installation%20e1ea1aac5239468fa946a6f1b73cc915.md)**: A step-by-step breakdown of setting up the necessary software environment for our 5G UAV emulation framework.
    
    [**Software Installation**](Master%20Thesis%20on%205G%20Emulation%20for%20UAV%20Services%205a9620531dcf4b50a1bd86f28ce30547/Software%20Installation%20e1ea1aac5239468fa946a6f1b73cc915.md)
    
- **[Custom Code Adjustments](Master%20Thesis%20on%205G%20Emulation%20for%20UAV%20Services%205a9620531dcf4b50a1bd86f28ce30547/Custom%20Code%20Adjustments%202b9150a5c73b4d0ba8b54a19dc7a2ece.md)**: Insights into the code modifications made to enhance the framework's simulation capabilities, explaining the reasoning and impact of these changes.
    
    [**Custom Code Adjustments**](Master%20Thesis%20on%205G%20Emulation%20for%20UAV%20Services%205a9620531dcf4b50a1bd86f28ce30547/Custom%20Code%20Adjustments%202b9150a5c73b4d0ba8b54a19dc7a2ece.md)
    
- **[Written Scripts and Network Configurations](Master%20Thesis%20on%205G%20Emulation%20for%20UAV%20Services%205a9620531dcf4b50a1bd86f28ce30547/Written%20Scripts%20and%20Network%20Configurations%209a5623c8906e414fb2552f551e516fe2.md)**: This section not only outlines the scripts I've meticulously crafted to navigate specific hurdles but also delves into various examples illustrating how I've set up diverse 5G network scenarios to cater to different UAV service requirements. It's a comprehensive showcase of the practical application of our research, demonstrating the versatility and adaptability of our emulation framework in simulating real-world conditions.
    
    [**Written Scripts and Network Configurations**](Master%20Thesis%20on%205G%20Emulation%20for%20UAV%20Services%205a9620531dcf4b50a1bd86f28ce30547/Written%20Scripts%20and%20Network%20Configurations%209a5623c8906e414fb2552f551e516fe2.md)
    

---

# **Deep Dive into Existing Frameworks**

This section examines the prevailing simulation and emulation tools in the context of 5G network performance analysis, specifically focusing on UAV service scenarios. A comprehensive understanding of these tools is crucial to identify the optimal framework for our research needs. We explore two major tools: ns-3 and Mininet-WiFi.

[ns-3 with 5G LENA](Master%20Thesis%20on%205G%20Emulation%20for%20UAV%20Services%205a9620531dcf4b50a1bd86f28ce30547/ns-3%20with%205G%20LENA%20b679b2cb195b48598ccaa489fdd226c3.md)

[Mininet-WiFi](Master%20Thesis%20on%205G%20Emulation%20for%20UAV%20Services%205a9620531dcf4b50a1bd86f28ce30547/Mininet-WiFi%20321cac38643f42a784aafebf377b5862.md)

---

# Challenges and Solutions

This section outlines the challenges faced and solutions found while merging Mininet-WiFi with 5G LENA to simulate UAV services in 5G networks. From interconnectivity issues to implementing realistic UAV mobility, we detail the steps taken to overcome these obstacles, paving the way for advanced UAV network simulations.

[Integration of Mininet-WiFi and ns-3 5G LENA](Master%20Thesis%20on%205G%20Emulation%20for%20UAV%20Services%205a9620531dcf4b50a1bd86f28ce30547/Integration%20of%20Mininet-WiFi%20and%20ns-3%205G%20LENA%20625aebd38ff1423cba35acca3ad9b8d1.md)

[Add 5G Core Network with Containernet](Master%20Thesis%20on%205G%20Emulation%20for%20UAV%20Services%205a9620531dcf4b50a1bd86f28ce30547/Add%205G%20Core%20Network%20with%20Containernet%20f1742bc20b3a44e7a8b413a430ee2d35.md)

[UAV Implementation](Master%20Thesis%20on%205G%20Emulation%20for%20UAV%20Services%205a9620531dcf4b50a1bd86f28ce30547/UAV%20Implementation%20014a2bed98054c8f9741bc63b0f4d90f.md)

---

# Performance **Testing and Visualization**

To be written…

# Final Solution

# To Do

- [ ]  Deepen knowledge on how setup own network and tweak with different parameters of 5G LENA
- [x]  Study Mininet-WiFi and tell why mininet-Wifi instead of mininet
- [x]  Setup Mininet-Wifi network
- [x]  Research Containernet
- [ ]  Make own Github Repository
- [ ]  Integrate both the software's
- [ ]  Add 5G core network services as Docker containers.
- [ ]  Study UAV mobility
- [ ]  Study UAV 5G integration with 3gpp.
- [ ]  Implement UAV in my framework
- [ ]  Make a network topology drawing of how my 5G network looks, with each software tool
- [ ]  Perform tests and showcase them
- [ ]  Write paper
- [ ]  Prepare for presentation

---

# Timeline

[Roadmap Master Thesis](Master%20Thesis%20on%205G%20Emulation%20for%20UAV%20Services%205a9620531dcf4b50a1bd86f28ce30547/Roadmap%20Master%20Thesis%2045b5bd8d37d34c098e7149eb27661a35.csv)