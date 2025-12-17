# Wrireshark_network_traffic_capture
- Task 5 – Network Traffic Capture and Protocol Analysis (Windows)
- Objective

To capture live network traffic on a Windows system using Wireshark, save the capture as a .pcap file, identify common network protocols, and briefly analyze their purpose.

- Tool Used

    Wireshark
    
    Operating System: Windows

- Steps Performed

    Installed Wireshark with Npcap on Windows
    
    Selected the active network interface (Wi-Fi/Ethernet)
    
    Started live packet capture
    
    Generated traffic by browsing websites and using ping commands
    
    Stopped the capture after sufficient traffic was collected
    
    Applied protocol filters to analyze packets
    
    Saved the capture as a .pcap file

- Packet Capture File

    File name: network_capture.pcap(The .pcap file was not uploaded publicly to avoid exposing sensitive network information.)
    
    Format: PCAP (Packet Capture)
    
    Description:
    Contains captured network packets generated during normal internet activity such as browsing and DNS resolution.

- Protocols Identified (Short Report)

    The following protocols were identified from the packet capture:
    
    1. DNS (Domain Name System)
    
        Used to resolve domain names into IP addresses
        
        Observed when accessing websites
        
        Filter used:
        
        dns
    
    2. TCP (Transmission Control Protocol)
    
        Provides reliable, connection-oriented communication
        
        Used by most application-layer protocols
        
        Handles packet ordering and retransmission
        
        Filter used:
        
        tcp
    
    3. HTTP / HTTPS
    
        Used for web communication
        
        HTTPS traffic observed over encrypted TLS connections
        
        HTTP requests and responses visible in packet details
        
        Filter used:
        
        http
    
    4. ICMP
    
        Used for network diagnostics
        
        Observed during ping requests
        
        Filter used:
        
        icmp

- Summary

    The captured traffic demonstrates how different protocols work together in normal network communication:
    
    DNS resolves website names
    
    TCP establishes reliable connections
    
    HTTP/HTTPS transfers web data
    
    ICMP assists in connectivity testing
    
    The .pcap file allows detailed offline analysis of these protocols.

- Conclusion

    This task provided hands-on experience with network packet capturing, protocol identification, and traffic analysis using Wireshark on Windows.
