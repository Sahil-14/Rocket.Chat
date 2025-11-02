# 📞📹 Rocket.Chat VoIP & Video Calling Flow Architecture

## Overview
This document details the complete VoIP and video calling system in Rocket.Chat, covering voice calls, video conferences, call management, and provider integration.

---

## 📊 VoIP & Video Calling Flow Diagram

```mermaid
graph TD
    A[📞 User Initiates Call] --> B{Call Type?}
    
    B -->|Voice Call| C[📞 VoIP Call Flow]
    B -->|Video Call| D[📹 Video Conference Flow]
    B -->|Group Call| E[👥 Group Conference Flow]
    
    C --> C1[Check VoIP Settings]
    C1 --> C2[Validate Room Permissions]
    C2 --> C3[Check User Permissions]
    C3 --> C4[Initialize SIP.js Client]
    C4 --> C5[Establish WebRTC Connection]
    C5 --> C6[Start Voice Call]
    
    D --> D1[Check Video Settings]
    D1 --> D2[Validate Conference Permissions]
    D2 --> D3[Select Video Provider]
    D3 --> D4[Create Conference Room]
    D4 --> D5[Generate Meeting URL]
    D5 --> D6[Start Video Conference]
    
    E --> E1[Check Group Call Settings]
    E1 --> E2[Validate Room Access]
    E2 --> E3[Create Group Conference]
    E3 --> E4[Notify Room Members]
    E4 --> E5[Start Group Conference]
    
    C6 --> F[Call Management]
    D6 --> F
    E5 --> F
    
    F --> F1[Call State Tracking]
    F1 --> F2[Participant Management]
    F2 --> F3[Call Recording]
    F3 --> F4[Call Controls]
    
    F4 --> G{Call Action?}
    G -->|Mute| H[Audio Mute/Unmute]
    G -->|Video| I[Video On/Off]
    G -->|Screen Share| J[Screen Sharing]
    G -->|Record| K[Call Recording]
    G -->|End Call| L[Call Termination]
    
    H --> M[Update Call State]
    I --> M
    J --> M
    K --> M
    L --> N[Call Cleanup]
    
    M --> F
    N --> O[Call History Update]
    O --> P[✅ Call Complete]
```

---

## 🔄 Detailed Call Processing Flow

### **1. VoIP Call Initiation Flow**

```mermaid
sequenceDiagram
    participant User as 👤 User
    participant Client as 🌐 Client
    participant VoIP as 📞 VoIP Service
    participant Permissions as 🔑 Permissions
    participant SIP as 🔌 SIP.js
    participant WebRTC as 🌐 WebRTC
    participant Server as 🖥️ Server
    
    User->>Client: Click call button
    Client->>Client: Check VoIP settings
    Client->>Permissions: Verify call permissions
    Permissions->>Permissions: Check user role
    Permissions->>Permissions: Check room permissions
    Permissions-->>Client: Permission granted
    
    Client->>VoIP: Initialize VoIP client
    VoIP->>VoIP: Load SIP.js configuration
    VoIP->>VoIP: Setup WebRTC constraints
    VoIP->>SIP: Create SIP session
    
    SIP->>SIP: Generate call ID
    SIP->>SIP: Setup media streams
    SIP->>WebRTC: Request user media
    WebRTC->>WebRTC: Get microphone access
    WebRTC-->>SIP: Audio stream ready
    
    SIP->>Server: Send call invitation
    Server->>Server: Validate call request
    Server->>Server: Create call record
    Server-->>SIP: Call invitation sent
    
    SIP->>Client: Call initiated
    Client->>Client: Show calling interface
    Client->>Client: Start call timer
    Client->>Client: Display call controls
```

### **2. Video Conference Flow**

```mermaid
sequenceDiagram
    participant User as 👤 User
    participant Client as 🌐 Client
    participant VideoConf as 📹 Video Conference
    participant Provider as 🎯 Provider System
    participant WebRTC as 🌐 WebRTC
    participant Server as 🖥️ Server
    participant Participants as 👥 Participants
    
    User->>Client: Start video conference
    Client->>VideoConf: Initialize video conference
    VideoConf->>VideoConf: Check video settings
    VideoConf->>Provider: Select video provider
    
    Provider->>Provider: Determine provider type
    Provider->>Provider: WebRTC/Jitsi/BigBlueButton
    
    alt WebRTC Provider
        Provider->>WebRTC: Setup WebRTC connection
        WebRTC->>WebRTC: Get camera/microphone
        WebRTC->>WebRTC: Create peer connection
        WebRTC->>WebRTC: Setup STUN/TURN servers
        WebRTC-->>Provider: WebRTC ready
    else Jitsi Provider
        Provider->>Provider: Generate Jitsi room URL
        Provider->>Provider: Configure Jitsi options
        Provider-->>VideoConf: Jitsi meeting URL
    else BigBlueButton Provider
        Provider->>Provider: Create BBB meeting
        Provider->>Provider: Generate join URLs
        Provider-->>VideoConf: BBB meeting URL
    end
    
    VideoConf->>Server: Create conference record
    Server->>Server: Store conference data
    Server->>Participants: Notify room members
    Participants->>Participants: Receive conference invitation
    
    VideoConf->>Client: Conference ready
    Client->>Client: Show video interface
    Client->>Client: Display participant list
    Client->>Client: Show video controls
```

### **3. Call Management & State Tracking**

```mermaid
sequenceDiagram
    participant Call as 📞 Call
    participant State as 📊 State Manager
    participant Participants as 👥 Participants
    participant Controls as 🎛️ Call Controls
    participant Recording as 📹 Recording
    participant Server as 🖥️ Server
    
    Call->>State: Initialize call state
    State->>State: Track call participants
    State->>State: Monitor call duration
    State->>State: Track call quality
    
    Participants->>Participants: Join call
    Participants->>State: Update participant list
    State->>State: Track participant status
    State->>Controls: Update call controls
    
    Controls->>Controls: Mute/unmute audio
    Controls->>Controls: Enable/disable video
    Controls->>Controls: Start/stop screen share
    Controls->>Controls: Start/stop recording
    
    Controls->>Recording: Start call recording
    Recording->>Recording: Capture audio/video
    Recording->>Recording: Store recording data
    Recording->>Server: Upload recording
    
    State->>State: Monitor call events
    State->>State: Handle participant actions
    State->>State: Update call statistics
    
    Call->>Call: End call
    Call->>State: Finalize call state
    State->>Server: Update call history
    Server->>Server: Store call data
```

---

## 🏗️ VoIP & Video Architecture Components

### **Key Files & Their Roles**

#### **VoIP Client Implementation**
```typescript
// File: packages/ui-voip/src/lib/VoipClient.ts
export class VoipClient {
    private sipClient: SIP.Session;
    private mediaStream: MediaStream;
    private callState: CallState = 'idle';
    
    async initializeCall(roomId: string, userId: string): Promise<void> {
        // 1. Check VoIP settings
        const voipEnabled = await this.checkVoipSettings();
        if (!voipEnabled) {
            throw new Error('VoIP is not enabled');
        }
        
        // 2. Validate permissions
        const hasPermission = await this.checkCallPermissions(roomId, userId);
        if (!hasPermission) {
            throw new Error('Call permission denied');
        }
        
        // 3. Initialize SIP client
        await this.initializeSIPClient();
        
        // 4. Get user media
        this.mediaStream = await navigator.mediaDevices.getUserMedia({
            audio: true,
            video: false
        });
        
        // 5. Create call session
        await this.createCallSession(roomId);
    }
    
    private async createCallSession(roomId: string): Promise<void> {
        // Create SIP session
        this.sipClient = new SIP.Session({
            uri: this.getSIPUri(roomId),
            media: {
                constraints: { audio: true, video: false }
            }
        });
        
        // Setup event handlers
        this.sipClient.on('accepted', this.handleCallAccepted.bind(this));
        this.sipClient.on('failed', this.handleCallFailed.bind(this));
        this.sipClient.on('ended', this.handleCallEnded.bind(this));
        
        // Start call
        await this.sipClient.call();
        this.callState = 'calling';
    }
}
```

#### **Video Conference Service**
```typescript
// File: server/services/video-conference/service.ts
export class VideoConferenceService {
    async createConference(roomId: string, userId: string, type: 'direct' | 'group'): Promise<IConference> {
        // 1. Validate conference permissions
        const hasPermission = await this.checkConferencePermissions(roomId, userId);
        if (!hasPermission) {
            throw new Meteor.Error('error-not-allowed');
        }
        
        // 2. Select video provider
        const provider = await this.selectVideoProvider(type);
        
        // 3. Create conference
        const conference = await this.createConferenceRecord(roomId, userId, type, provider);
        
        // 4. Generate meeting URL
        const meetingUrl = await this.generateMeetingUrl(conference, provider);
        
        // 5. Notify participants
        await this.notifyParticipants(roomId, conference);
        
        return {
            ...conference,
            meetingUrl
        };
    }
    
    private async selectVideoProvider(type: string): Promise<IVideoProvider> {
        const settings = await Settings.getMultiple([
            'VideoConf_Enable',
            'VideoConf_Provider',
            'VideoConf_WebRTC_Enable'
        ]);
        
        if (!settings.VideoConf_Enable) {
            throw new Meteor.Error('error-video-conference-disabled');
        }
        
        // Select provider based on settings
        switch (settings.VideoConf_Provider) {
            case 'webrtc':
                return new WebRTCProvider();
            case 'jitsi':
                return new JitsiProvider();
            case 'bigbluebutton':
                return new BigBlueButtonProvider();
            default:
                return new WebRTCProvider();
        }
    }
}
```

#### **Call State Management**
```typescript
// File: client/lib/voip/VoIPUser.ts
export class VoIPUser {
    private callState: CallState = 'idle';
    private participants: Map<string, IParticipant> = new Map();
    private callDuration: number = 0;
    private callTimer: NodeJS.Timeout;
    
    async joinCall(conferenceId: string): Promise<void> {
        // 1. Update call state
        this.callState = 'joining';
        
        // 2. Connect to conference
        await this.connectToConference(conferenceId);
        
        // 3. Initialize call controls
        await this.initializeCallControls();
        
        // 4. Start call timer
        this.startCallTimer();
        
        // 5. Update state
        this.callState = 'connected';
    }
    
    private startCallTimer(): void {
        this.callTimer = setInterval(() => {
            this.callDuration += 1;
            this.updateCallDisplay();
        }, 1000);
    }
    
    async muteAudio(muted: boolean): Promise<void> {
        if (this.mediaStream) {
            this.mediaStream.getAudioTracks().forEach(track => {
                track.enabled = !muted;
            });
        }
        
        // Update participant state
        await this.updateParticipantState({
            userId: this.userId,
            audioMuted: muted
        });
    }
    
    async enableVideo(enabled: boolean): Promise<void> {
        if (this.mediaStream) {
            this.mediaStream.getVideoTracks().forEach(track => {
                track.enabled = enabled;
            });
        }
        
        // Update participant state
        await this.updateParticipantState({
            userId: this.userId,
            videoEnabled: enabled
        });
    }
}
```

---

## 🎯 Video Provider Integration

### **Provider Selection Flow**

```mermaid
graph TD
    A[📹 Video Conference Request] --> B[⚙️ Check Settings]
    B --> C{VideoConf_Enable?}
    
    C -->|Yes| D[🎯 Select Provider]
    C -->|No| E[❌ Video Disabled]
    
    D --> F{Provider Type?}
    F -->|WebRTC| G[🌐 WebRTC Provider]
    F -->|Jitsi| H[🔗 Jitsi Provider]
    F -->|BigBlueButton| I[📊 BBB Provider]
    F -->|Custom| J[🔧 Custom Provider]
    
    G --> K[WebRTC Configuration]
    H --> L[Jitsi Configuration]
    I --> M[BBB Configuration]
    J --> N[Custom Configuration]
    
    K --> O[Generate Meeting URL]
    L --> O
    M --> O
    N --> O
    
    O --> P[📡 Notify Participants]
    P --> Q[🎯 Conference Ready]
    
    E --> R[Show Error Message]
```

### **Provider Implementation Patterns**

```typescript
// File: server/lib/videoConfProviders.ts
export interface IVideoProvider {
    name: string;
    createMeeting(conference: IConference): Promise<string>;
    joinMeeting(meetingUrl: string, user: IUser): Promise<void>;
    endMeeting(meetingId: string): Promise<void>;
}

export class WebRTCProvider implements IVideoProvider {
    name = 'webrtc';
    
    async createMeeting(conference: IConference): Promise<string> {
        // 1. Generate unique meeting ID
        const meetingId = Random.id();
        
        // 2. Create WebRTC room
        const room = await this.createWebRTCRoom(meetingId);
        
        // 3. Generate join URL
        const joinUrl = `${window.location.origin}/video-conf/${meetingId}`;
        
        // 4. Store meeting data
        await VideoConferenceMeetings.insertOne({
            _id: meetingId,
            conferenceId: conference._id,
            provider: this.name,
            room: room,
            createdAt: new Date()
        });
        
        return joinUrl;
    }
    
    async joinMeeting(meetingUrl: string, user: IUser): Promise<void> {
        // 1. Extract meeting ID from URL
        const meetingId = this.extractMeetingId(meetingUrl);
        
        // 2. Get meeting data
        const meeting = await VideoConferenceMeetings.findOneById(meetingId);
        if (!meeting) {
            throw new Meteor.Error('error-meeting-not-found');
        }
        
        // 3. Join WebRTC room
        await this.joinWebRTCRoom(meeting.room, user);
    }
}

export class JitsiProvider implements IVideoProvider {
    name = 'jitsi';
    
    async createMeeting(conference: IConference): Promise<string> {
        // 1. Generate Jitsi room name
        const roomName = `rocketchat-${conference._id}`;
        
        // 2. Configure Jitsi options
        const jitsiOptions = {
            roomName,
            width: 700,
            height: 700,
            parentNode: document.querySelector('#jitsi-container'),
            userInfo: {
                displayName: conference.createdBy.name
            }
        };
        
        // 3. Generate Jitsi URL
        const jitsiUrl = `https://meet.jit.si/${roomName}`;
        
        return jitsiUrl;
    }
}
```

---

## 📞 Call Controls & Features

### **Call Control Flow**

```mermaid
sequenceDiagram
    participant User as 👤 User
    participant Controls as 🎛️ Call Controls
    participant Media as 📹 Media Stream
    participant State as 📊 Call State
    participant Server as 🖥️ Server
    
    User->>Controls: Click mute button
    Controls->>Media: Mute audio track
    Media->>Media: Disable microphone
    Media-->>Controls: Audio muted
    Controls->>State: Update call state
    State->>Server: Broadcast state change
    Server->>Server: Update participant state
    
    User->>Controls: Click video button
    Controls->>Media: Toggle video track
    Media->>Media: Enable/disable camera
    Media-->>Controls: Video toggled
    Controls->>State: Update call state
    State->>Server: Broadcast state change
    
    User->>Controls: Click screen share
    Controls->>Media: Request screen capture
    Media->>Media: Get screen stream
    Media-->>Controls: Screen sharing active
    Controls->>State: Update call state
    State->>Server: Broadcast screen share
    
    User->>Controls: Click record
    Controls->>Media: Start recording
    Media->>Media: Capture audio/video
    Media->>Server: Upload recording data
    Server->>Server: Store recording
    Server-->>Controls: Recording started
```

### **Call Recording System**

```typescript
// File: client/lib/voip/CallRecording.ts
export class CallRecording {
    private mediaRecorder: MediaRecorder;
    private recordedChunks: Blob[] = [];
    private isRecording: boolean = false;
    
    async startRecording(mediaStream: MediaStream): Promise<void> {
        // 1. Create MediaRecorder
        this.mediaRecorder = new MediaRecorder(mediaStream, {
            mimeType: 'video/webm;codecs=vp9'
        });
        
        // 2. Setup event handlers
        this.mediaRecorder.ondataavailable = (event) => {
            if (event.data.size > 0) {
                this.recordedChunks.push(event.data);
            }
        };
        
        this.mediaRecorder.onstop = async () => {
            await this.saveRecording();
        };
        
        // 3. Start recording
        this.mediaRecorder.start(1000); // Record in 1-second chunks
        this.isRecording = true;
    }
    
    async stopRecording(): Promise<void> {
        if (this.mediaRecorder && this.isRecording) {
            this.mediaRecorder.stop();
            this.isRecording = false;
        }
    }
    
    private async saveRecording(): Promise<void> {
        // 1. Create blob from chunks
        const blob = new Blob(this.recordedChunks, {
            type: 'video/webm'
        });
        
        // 2. Create file from blob
        const file = new File([blob], `call-recording-${Date.now()}.webm`, {
            type: 'video/webm'
        });
        
        // 3. Upload to server
        const formData = new FormData();
        formData.append('file', file);
        formData.append('roomId', this.roomId);
        formData.append('callId', this.callId);
        
        await fetch('/api/v1/voip/recordings', {
            method: 'POST',
            body: formData
        });
    }
}
```

---

## 🔧 Call Quality & Performance

### **Call Quality Monitoring**

```mermaid
graph TD
    A[📞 Active Call] --> B[📊 Quality Monitoring]
    B --> C[🌐 Network Quality]
    B --> D[🎤 Audio Quality]
    B --> E[📹 Video Quality]
    B --> F[⚡ Performance Metrics]
    
    C --> C1[Bandwidth Measurement]
    C --> C2[Latency Check]
    C --> C3[Packet Loss]
    
    D --> D1[Audio Level Monitoring]
    D --> D2[Echo Detection]
    D --> D3[Noise Reduction]
    
    E --> E1[Frame Rate Monitoring]
    E --> E2[Resolution Quality]
    E --> E3[Video Bitrate]
    
    F --> F1[CPU Usage]
    F --> F2[Memory Usage]
    F --> F3[Battery Impact]
    
    C1 --> G[Quality Assessment]
    C2 --> G
    C3 --> G
    D1 --> G
    D2 --> G
    D3 --> G
    E1 --> G
    E2 --> G
    E3 --> G
    F1 --> G
    F2 --> G
    F3 --> G
    
    G --> H{Quality Good?}
    H -->|Yes| I[✅ Maintain Call]
    H -->|No| J[🔄 Adjust Quality]
    
    J --> K[Reduce Video Quality]
    J --> L[Switch to Audio Only]
    J --> M[Change Codec]
    
    K --> I
    L --> I
    M --> I
```

### **Performance Optimization**

```typescript
// File: client/lib/voip/CallQuality.ts
export class CallQualityMonitor {
    private qualityMetrics = {
        audioLevel: 0,
        videoBitrate: 0,
        networkLatency: 0,
        packetLoss: 0
    };
    
    async monitorCallQuality(peerConnection: RTCPeerConnection): Promise<void> {
        // 1. Monitor audio levels
        this.monitorAudioLevel();
        
        // 2. Monitor video quality
        this.monitorVideoQuality(peerConnection);
        
        // 3. Monitor network quality
        this.monitorNetworkQuality(peerConnection);
        
        // 4. Adjust quality based on metrics
        this.adjustQuality();
    }
    
    private async monitorAudioLevel(): Promise<void> {
        const audioContext = new AudioContext();
        const analyser = audioContext.createAnalyser();
        
        // Connect audio stream to analyser
        const source = audioContext.createMediaStreamSource(this.mediaStream);
        source.connect(analyser);
        
        // Monitor audio levels
        const dataArray = new Uint8Array(analyser.frequencyBinCount);
        analyser.getByteFrequencyData(dataArray);
        
        // Calculate average audio level
        const average = dataArray.reduce((a, b) => a + b) / dataArray.length;
        this.qualityMetrics.audioLevel = average;
    }
    
    private async adjustQuality(): Promise<void> {
        // Adjust video quality based on network conditions
        if (this.qualityMetrics.networkLatency > 200) {
            await this.reduceVideoQuality();
        }
        
        // Switch to audio-only if video quality is poor
        if (this.qualityMetrics.videoBitrate < 100000) {
            await this.switchToAudioOnly();
        }
    }
}
```

---

## 🚀 Implementation Guidelines

### **1. VoIP & Video Calling Best Practices**
- Use WebRTC for peer-to-peer communication
- Implement proper media constraints
- Handle network quality degradation gracefully
- Provide clear call controls and feedback
- Implement proper error handling

### **2. Performance Considerations**
- Monitor call quality in real-time
- Adjust media quality based on network conditions
- Use efficient codecs for audio/video
- Implement proper resource cleanup
- Optimize for mobile devices

### **3. Security Measures**
- Use secure WebRTC connections
- Implement proper authentication for calls
- Validate all media inputs
- Protect against unauthorized access
- Encrypt call data when possible

### **4. Scalability Patterns**
- Use multiple video providers
- Implement load balancing for video servers
- Use CDN for video content delivery
- Implement proper session management
- Plan for high concurrent call loads

This VoIP and video calling system ensures high-quality, secure, and scalable communication in Rocket.Chat, with proper handling of different call types and provider integrations. 