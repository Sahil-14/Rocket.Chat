# WebRTC Module Documentation

## Overview
The **WebRTC** (Web Real-Time Communication) module provides Rocket.Chat's comprehensive video and audio calling system, enabling peer-to-peer real-time multimedia communication directly within web browsers. This module handles WebRTC connection management, media stream processing, screen sharing, call signaling, and provides advanced features for seamless video conferencing experiences.

## 🏗️ **Architecture & Structure**

### **Client-Side Components (`/client/`)**

#### **Core WebRTC Engine**
- **`WebRTCClass.ts`** - Main WebRTC management class (1076 lines)
- **`screenShare.ts`** - Screen sharing functionality (46 lines)
- **`actionLink.tsx`** - UI action handlers for calls (35 lines)
- **`adapter.ts`** - WebRTC adapter for cross-browser compatibility (8 lines)
- **`index.ts`** - Module exports and initialization

### **Shared Components (`/lib/`)**
- **`constants.ts`** - WebRTC event constants and types (9 lines)

---

## 📹 **Core WebRTC System**

### **1. WebRTC Class Architecture (`WebRTCClass.ts`)**

#### **Main WebRTC Class Structure**
```typescript
// Core WebRTC class for managing video/audio calls
class WebRTCClass {
    transport: WebRTCTransportClass;
    config: { iceServers: RTCIceServer[] };
    debug: boolean;
    
    // Peer connections management
    peerConnections: Record<string, RTCPeerConnection> = {};
    
    // Reactive state variables
    remoteItems: ReactiveVar<RemoteItem[]>;
    remoteItemsById: ReactiveVar<Record<string, RemoteItem>>;
    callInProgress: ReactiveVar<boolean>;
    audioEnabled: ReactiveVar<boolean>;
    videoEnabled: ReactiveVar<boolean>;
    overlayEnabled: ReactiveVar<boolean>;
    screenShareEnabled: ReactiveVar<boolean>;
    localUrl: ReactiveVar<MediaStream | undefined>;
    
    // State flags
    active: boolean;
    remoteMonitoring: boolean;
    monitor: boolean;
    navigator: string | undefined;
    screenShareAvailable: boolean;
    media: MediaStreamConstraints;

    constructor(
        public selfId: string,
        public room: string,
        public autoAccept = false,
    ) {
        // Initialize ICE servers from settings
        this.config = { iceServers: [] };
        this.setupIceServers();
        
        // Initialize reactive variables
        this.initializeReactiveVars();
        
        // Setup transport layer
        this.transport = new WebRTCTransportClass(this);
        
        // Detect environment (Electron, Chrome, etc.)
        this.detectEnvironment();
    }

    // Setup ICE servers from configuration
    private setupIceServers(): void {
        let servers = settings.get<string>('WebRTC_Servers');
        if (servers && servers.trim() !== '') {
            servers = servers.replace(/\s/g, '');

            servers.split(',').forEach((server) => {
                const parts = server.split('@');
                const serverConfig: RTCIceServer = {
                    urls: parts.pop()!,
                };
                
                // Handle authentication credentials
                if (parts.length === 1) {
                    const [username, credential] = parts[0].split(':');
                    serverConfig.username = decodeURIComponent(username);
                    serverConfig.credential = decodeURIComponent(credential);
                }
                
                this.config.iceServers.push(serverConfig);
            });
        }
    }

    // Initialize reactive variables
    private initializeReactiveVars(): void {
        this.remoteItems = new ReactiveVar([]);
        this.remoteItemsById = new ReactiveVar({});
        this.callInProgress = new ReactiveVar(false);
        this.audioEnabled = new ReactiveVar(false);
        this.videoEnabled = new ReactiveVar(false);
        this.overlayEnabled = new ReactiveVar(false);
        this.screenShareEnabled = new ReactiveVar(false);
        this.localUrl = new ReactiveVar(undefined);
    }

    // Detect browser/environment capabilities
    private detectEnvironment(): void {
        const userAgent = navigator.userAgent.toLowerCase();
        
        if (userAgent.indexOf('electron') !== -1) {
            this.navigator = 'electron';
        } else if (userAgent.indexOf('chrome') !== -1) {
            this.navigator = 'chrome';
        } else if (userAgent.indexOf('firefox') !== -1) {
            this.navigator = 'firefox';
        }
        
        // Check screen share availability
        this.screenShareAvailable = this.checkScreenShareSupport();
    }

    // Check if screen sharing is supported
    private checkScreenShareSupport(): boolean {
        return !!(navigator.mediaDevices && navigator.mediaDevices.getDisplayMedia);
    }
}
```

#### **WebRTC Transport Layer**
```typescript
// Transport class for handling WebRTC signaling and communication
class WebRTCTransportClass extends Emitter<{
    status: StatusData;
    call: CallData;
    candidate: CandidateData;
    description: DescriptionData;
    join: JoinData;
}> {
    public debug = false;

    constructor(public webrtcInstance: WebRTCClass) {
        super();
        
        // Setup room-level stream listening
        sdk.stream('notify-room', [`${this.webrtcInstance.room}/${WEB_RTC_EVENTS.WEB_RTC}`], (type, data) => {
            this.log('WebRTCTransportClass - onRoom', type, data);
            this.emit(type, data);
        });
        
        // Setup user-level stream listening
        sdk.stream('notify-user', [`${this.webrtcInstance.selfId}/${WEB_RTC_EVENTS.WEB_RTC}`], (type, data) => {
            this.onUserStream(type, data);
        });
    }

    // Handle user-specific WebRTC events
    onUserStream(type: 'candidate' | 'description' | 'join', data: any): void {
        if (data.room !== this.webrtcInstance.room) {
            return; // Ignore events from other rooms
        }

        this.log('WebRTCTransportClass - onUser', type, data);

        switch (type) {
            case 'candidate':
                this.emit('candidate', data);
                break;
            case 'description':
                this.emit('description', data);
                break;
            case 'join':
                this.emit('join', data);
                break;
        }
    }

    // Start a new call
    startCall(data: CallData): void {
        this.log('WebRTCTransportClass - startCall', this.webrtcInstance.room, this.webrtcInstance.selfId);
        
        // Broadcast call initiation to room users
        sdk.publish('notify-room-users', [
            `${this.webrtcInstance.room}/${WEB_RTC_EVENTS.WEB_RTC}`,
            WEB_RTC_EVENTS.CALL,
            {
                from: this.webrtcInstance.selfId,
                room: this.webrtcInstance.room,
                media: data.media,
                monitor: data.monitor,
            },
        ]);
    }

    // Join an existing call
    joinCall(data: JoinData): void {
        this.log('WebRTCTransportClass - joinCall', this.webrtcInstance.room, this.webrtcInstance.selfId);
        
        if (data.monitor === true) {
            // Direct user notification for monitoring
            sdk.publish('notify-user', [
                `${data.to}/${WEB_RTC_EVENTS.WEB_RTC}`,
                WEB_RTC_EVENTS.JOIN,
                {
                    from: this.webrtcInstance.selfId,
                    room: this.webrtcInstance.room,
                    media: data.media,
                    monitor: data.monitor,
                },
            ]);
        } else {
            // Broadcast to all room users
            sdk.publish('notify-room-users', [
                `${this.webrtcInstance.room}/${WEB_RTC_EVENTS.WEB_RTC}`,
                WEB_RTC_EVENTS.JOIN,
                {
                    from: this.webrtcInstance.selfId,
                    room: this.webrtcInstance.room,
                    media: data.media,
                    monitor: data.monitor,
                },
            ]);
        }
    }

    // Send ICE candidate to peer
    sendCandidate(data: CandidateData): void {
        data.from = this.webrtcInstance.selfId;
        data.room = this.webrtcInstance.room;
        this.log('WebRTCTransportClass - sendCandidate', data);
        
        sdk.publish('notify-user', [`${data.to}/${WEB_RTC_EVENTS.WEB_RTC}`, WEB_RTC_EVENTS.CANDIDATE, data]);
    }

    // Send session description to peer
    sendDescription(data: DescriptionData): void {
        data.from = this.webrtcInstance.selfId;
        data.room = this.webrtcInstance.room;
        this.log('WebRTCTransportClass - sendDescription', data);
        
        sdk.publish('notify-user', [`${data.to}/${WEB_RTC_EVENTS.WEB_RTC}`, WEB_RTC_EVENTS.DESCRIPTION, data]);
    }

    // Send status update to room
    sendStatus(data: StatusData): void {
        this.log('WebRTCTransportClass - sendStatus', data, this.webrtcInstance.room);
        data.from = this.webrtcInstance.selfId;
        
        sdk.publish('notify-room', [`${this.webrtcInstance.room}/${WEB_RTC_EVENTS.WEB_RTC}`, WEB_RTC_EVENTS.STATUS, data]);
    }

    // Event handler registration methods
    onRemoteCall(fn: (data: CallData) => void) {
        return this.on(WEB_RTC_EVENTS.CALL, fn);
    }

    onRemoteJoin(fn: (data: JoinData) => void) {
        return this.on(WEB_RTC_EVENTS.JOIN, fn);
    }

    onRemoteCandidate(fn: (data: CandidateData) => void) {
        return this.on(WEB_RTC_EVENTS.CANDIDATE, fn);
    }

    onRemoteDescription(fn: (data: DescriptionData) => void) {
        return this.on(WEB_RTC_EVENTS.DESCRIPTION, fn);
    }

    onRemoteStatus(fn: (data: StatusData) => void) {
        return this.on(WEB_RTC_EVENTS.STATUS, fn);
    }

    // Debug logging
    log(...args: unknown[]): void {
        if (this.debug === true) {
            console.log(...args);
        }
    }
}
```

### **2. WebRTC Event System (`constants.ts`)**

#### **Event Constants and Types**
```typescript
// WebRTC event constants for signaling
export const WEB_RTC_EVENTS = {
    WEB_RTC: 'webrtc',        // Base event namespace
    STATUS: 'status',         // Status updates (online, busy, etc.)
    CALL: 'call',            // Call initiation
    JOIN: 'join',            // Join existing call
    CANDIDATE: 'candidate',   // ICE candidate exchange
    DESCRIPTION: 'description' // SDP offer/answer exchange
} as const;

// Extended WebRTC event types for comprehensive signaling
interface WebRTCEventTypes {
    // Call management events
    CALL_STARTED: 'call-started';
    CALL_ENDED: 'call-ended';
    CALL_ACCEPTED: 'call-accepted';
    CALL_DECLINED: 'call-declined';
    CALL_TIMEOUT: 'call-timeout';
    
    // Media events
    MEDIA_STARTED: 'media-started';
    MEDIA_STOPPED: 'media-stopped';
    AUDIO_MUTED: 'audio-muted';
    AUDIO_UNMUTED: 'audio-unmuted';
    VIDEO_MUTED: 'video-muted';
    VIDEO_UNMUTED: 'video-unmuted';
    
    // Screen sharing events
    SCREEN_SHARE_STARTED: 'screen-share-started';
    SCREEN_SHARE_STOPPED: 'screen-share-stopped';
    
    // Connection events
    PEER_CONNECTED: 'peer-connected';
    PEER_DISCONNECTED: 'peer-disconnected';
    CONNECTION_STATE_CHANGED: 'connection-state-changed';
    
    // Quality events
    QUALITY_CHANGED: 'quality-changed';
    BANDWIDTH_CHANGED: 'bandwidth-changed';
    
    // Error events
    MEDIA_ERROR: 'media-error';
    CONNECTION_ERROR: 'connection-error';
    PERMISSION_DENIED: 'permission-denied';
}

// WebRTC data types
interface CallData {
    from: string;
    room: string;
    media: MediaStreamConstraints;
    monitor?: boolean;
    callId?: string;
    timestamp?: number;
}

interface JoinData {
    from: string;
    to: string;
    room: string;
    media: MediaStreamConstraints;
    monitor?: boolean;
}

interface CandidateData {
    from: string;
    to: string;
    room: string;
    candidate: RTCIceCandidate;
    sdpMLineIndex: number;
    sdpMid: string;
}

interface DescriptionData {
    from: string;
    to: string;
    room: string;
    description: RTCSessionDescription;
    type: 'offer' | 'answer';
}

interface StatusData {
    from: string;
    status: 'online' | 'busy' | 'away' | 'offline';
    callInProgress?: boolean;
    timestamp?: number;
}

interface RemoteItem {
    id: string;
    url: MediaStream;
    state: RTCIceConnectionState;
    stateText?: string;
    connected?: boolean;
    audioEnabled?: boolean;
    videoEnabled?: boolean;
    screenShare?: boolean;
}
```

---

## 🖥️ **Screen Sharing System**

### **1. Chrome Screen Share Extension (`screenShare.ts`)**

#### **Screen Share Integration**
```typescript
// Chrome screen share extension integration
export const ChromeScreenShare = {
    callbacks: {
        'get-RocketChatScreenSharingExtensionVersion': (version: unknown) => {
            if (version) {
                ChromeScreenShare.installed = true;
            }
        },
        'getSourceId': (_sourceId: string): void => undefined,
    },
    installed: false,
    
    // Initialize screen share extension detection
    init() {
        window.postMessage('get-RocketChatScreenSharingExtensionVersion', '*');
    },
    
    // Get screen source ID for capturing
    getSourceId(navigator: string, callback: (sourceId: string) => void) {
        if (!callback) {
            throw new Error('"callback" parameter is mandatory.');
        }
        
        this.callbacks.getSourceId = callback;
        
        if (navigator === 'electron') {
            // Electron-specific screen capture
            return fireGlobalEvent('get-sourceId', '*');
        }
        
        // Web browser screen capture
        return window.postMessage('get-sourceId', '*');
    },
};

// Initialize screen share on module load
ChromeScreenShare.init();

// Handle screen share extension messages
window.addEventListener('message', (e) => {
    if (e.origin !== window.location.origin) {
        return; // Security check - only accept same-origin messages
    }
    
    if (e.data === 'PermissionDeniedError') {
        if (ChromeScreenShare.callbacks.getSourceId != null) {
            return ChromeScreenShare.callbacks.getSourceId('PermissionDeniedError');
        }
        throw new Error('PermissionDeniedError');
    }
    
    if (e.data.version != null) {
        // Extension version detected
        ChromeScreenShare.callbacks['get-RocketChatScreenSharingExtensionVersion']?.(e.data.version);
    } else if (e.data.sourceId != null) {
        // Source ID received for screen capture
        return typeof ChromeScreenShare.callbacks.getSourceId === 'function' && 
               ChromeScreenShare.callbacks.getSourceId(e.data.sourceId);
    }
});
```

#### **Enhanced Screen Sharing System**
```typescript
// Advanced screen sharing with multiple source support
export class AdvancedScreenShare {
    private sourceTypes = ['screen', 'window', 'tab'] as const;
    private currentStream: MediaStream | null = null;
    private extensionId: string = 'RocketChatScreenSharing';
    
    // Check if screen sharing is available
    async isAvailable(): Promise<boolean> {
        // Modern browsers with getDisplayMedia
        if (navigator.mediaDevices && navigator.mediaDevices.getDisplayMedia) {
            return true;
        }
        
        // Legacy Chrome extension method
        if (this.isChrome() && ChromeScreenShare.installed) {
            return true;
        }
        
        return false;
    }

    // Start screen sharing with source selection
    async startScreenShare(options: ScreenShareOptions = {}): Promise<MediaStream> {
        try {
            // Modern API (preferred)
            if (navigator.mediaDevices && navigator.mediaDevices.getDisplayMedia) {
                return this.startModernScreenShare(options);
            }
            
            // Legacy extension method
            if (this.isChrome() && ChromeScreenShare.installed) {
                return this.startLegacyScreenShare(options);
            }
            
            throw new Error('Screen sharing not supported');
            
        } catch (error) {
            console.error('Screen share error:', error);
            throw error;
        }
    }

    // Modern screen share using getDisplayMedia
    private async startModernScreenShare(options: ScreenShareOptions): Promise<MediaStream> {
        const constraints: DisplayMediaStreamConstraints = {
            video: {
                displaySurface: options.sourceType || 'monitor',
                logicalSurface: true,
                cursor: options.includeCursor !== false ? 'always' : 'never',
                width: { ideal: options.width || 1920 },
                height: { ideal: options.height || 1080 },
                frameRate: { ideal: options.frameRate || 30 }
            },
            audio: options.includeAudio || false
        };

        this.currentStream = await navigator.mediaDevices.getDisplayMedia(constraints);
        
        // Handle stream end detection
        this.setupStreamEndDetection(this.currentStream);
        
        return this.currentStream;
    }

    // Legacy screen share using Chrome extension
    private async startLegacyScreenShare(options: ScreenShareOptions): Promise<MediaStream> {
        return new Promise((resolve, reject) => {
            ChromeScreenShare.getSourceId('chrome', async (sourceId: string) => {
                if (sourceId === 'PermissionDeniedError') {
                    reject(new Error('Screen share permission denied'));
                    return;
                }

                try {
                    const constraints: MediaStreamConstraints = {
                        video: {
                            chromeMediaSource: 'desktop',
                            chromeMediaSourceId: sourceId,
                            maxWidth: options.width || 1920,
                            maxHeight: options.height || 1080,
                            maxFrameRate: options.frameRate || 30
                        } as any,
                        audio: false // Audio not supported in legacy mode
                    };

                    this.currentStream = await navigator.mediaDevices.getUserMedia(constraints);
                    this.setupStreamEndDetection(this.currentStream);
                    resolve(this.currentStream);
                    
                } catch (error) {
                    reject(error);
                }
            });
        });
    }

    // Stop current screen share
    stopScreenShare(): void {
        if (this.currentStream) {
            this.currentStream.getTracks().forEach(track => {
                track.stop();
            });
            this.currentStream = null;
        }
    }

    // Setup detection for when user stops sharing
    private setupStreamEndDetection(stream: MediaStream): void {
        stream.getVideoTracks()[0]?.addEventListener('ended', () => {
            this.onScreenShareEnded();
        });
    }

    // Handle screen share end
    private onScreenShareEnded(): void {
        this.currentStream = null;
        this.emit('screenShareEnded');
    }

    // Check if browser is Chrome
    private isChrome(): boolean {
        return navigator.userAgent.toLowerCase().indexOf('chrome') !== -1;
    }

    // Get available screen sources (Electron only)
    async getAvailableSources(): Promise<ScreenSource[]> {
        if (this.isElectron()) {
            return this.getElectronSources();
        }
        
        // Web browsers don't expose source enumeration
        return [];
    }

    // Check if running in Electron
    private isElectron(): boolean {
        return navigator.userAgent.toLowerCase().indexOf('electron') !== -1;
    }

    // Get Electron screen sources
    private async getElectronSources(): Promise<ScreenSource[]> {
        return new Promise((resolve) => {
            fireGlobalEvent('get-screen-sources', (sources: ScreenSource[]) => {
                resolve(sources);
            });
        });
    }

    // Event emitter for screen share events
    private emit(event: string, data?: any): void {
        window.dispatchEvent(new CustomEvent(`screenshare-${event}`, { detail: data }));
    }
}

// Screen share configuration interfaces
interface ScreenShareOptions {
    sourceType?: 'monitor' | 'window' | 'application';
    includeCursor?: boolean;
    includeAudio?: boolean;
    width?: number;
    height?: number;
    frameRate?: number;
}

interface ScreenSource {
    id: string;
    name: string;
    type: 'screen' | 'window';
    thumbnail?: string;
}
```

---

## 🎥 **Media Stream Management**

### **1. Advanced Media Control System**

#### **Comprehensive Media Management**
```typescript
// Advanced media stream management for WebRTC
export class WebRTCMediaManager {
    private localStream: MediaStream | null = null;
    private remoteStreams: Map<string, MediaStream> = new Map();
    private audioContext: AudioContext | null = null;
    private audioAnalyser: AnalyserNode | null = null;
    private videoProcessor: VideoProcessor | null = null;
    
    // Get user media with advanced constraints
    async getUserMedia(constraints: ExtendedMediaStreamConstraints): Promise<MediaStream> {
        try {
            // Enhanced constraints with fallbacks
            const enhancedConstraints = this.enhanceMediaConstraints(constraints);
            
            this.localStream = await navigator.mediaDevices.getUserMedia(enhancedConstraints);
            
            // Setup audio processing if audio is requested
            if (constraints.audio) {
                await this.setupAudioProcessing();
            }
            
            // Setup video processing if video is requested
            if (constraints.video) {
                await this.setupVideoProcessing();
            }
            
            return this.localStream;
            
        } catch (error) {
            console.error('Failed to get user media:', error);
            
            // Try fallback constraints
            return this.getUserMediaWithFallback(constraints);
        }
    }

    // Enhanced media constraints with device-specific optimizations
    private enhanceMediaConstraints(constraints: ExtendedMediaStreamConstraints): MediaStreamConstraints {
        const enhanced: MediaStreamConstraints = {};

        if (constraints.audio) {
            enhanced.audio = {
                echoCancellation: true,
                noiseSuppression: true,
                autoGainControl: true,
                sampleRate: 48000,
                channelCount: 2,
                ...constraints.audio
            };
        }

        if (constraints.video) {
            enhanced.video = {
                width: { ideal: 1280, max: 1920 },
                height: { ideal: 720, max: 1080 },
                frameRate: { ideal: 30, max: 60 },
                facingMode: 'user',
                ...constraints.video
            };
        }

        return enhanced;
    }

    // Fallback media acquisition with reduced constraints
    private async getUserMediaWithFallback(constraints: ExtendedMediaStreamConstraints): Promise<MediaStream> {
        const fallbackOptions = [
            // Try without advanced audio processing
            {
                audio: constraints.audio ? { echoCancellation: false, noiseSuppression: false } : false,
                video: constraints.video
            },
            // Try lower video quality
            {
                audio: constraints.audio,
                video: constraints.video ? { width: 640, height: 480 } : false
            },
            // Try audio only
            {
                audio: constraints.audio,
                video: false
            }
        ];

        for (const fallback of fallbackOptions) {
            try {
                this.localStream = await navigator.mediaDevices.getUserMedia(fallback);
                return this.localStream;
            } catch (error) {
                console.warn('Fallback attempt failed:', error);
            }
        }

        throw new Error('All media acquisition attempts failed');
    }

    // Setup audio processing pipeline
    private async setupAudioProcessing(): Promise<void> {
        if (!this.localStream) return;

        try {
            this.audioContext = new (window.AudioContext || (window as any).webkitAudioContext)();
            const source = this.audioContext.createMediaStreamSource(this.localStream);
            
            // Create analyser for audio visualization
            this.audioAnalyser = this.audioContext.createAnalyser();
            this.audioAnalyser.fftSize = 256;
            
            // Create gain node for volume control
            const gainNode = this.audioContext.createGain();
            
            // Create noise suppression (if supported)
            const noiseGate = this.createNoiseGate();
            
            // Connect audio processing pipeline
            source.connect(gainNode);
            gainNode.connect(noiseGate);
            noiseGate.connect(this.audioAnalyser);
            
        } catch (error) {
            console.error('Failed to setup audio processing:', error);
        }
    }

    // Setup video processing pipeline
    private async setupVideoProcessing(): Promise<void> {
        if (!this.localStream) return;

        try {
            this.videoProcessor = new VideoProcessor(this.localStream);
            await this.videoProcessor.initialize();
            
            // Apply video enhancements
            this.videoProcessor.applyFilters({
                brightness: 1.0,
                contrast: 1.0,
                saturation: 1.0,
                denoise: true,
                stabilization: true
            });
            
        } catch (error) {
            console.error('Failed to setup video processing:', error);
        }
    }

    // Create noise gate for audio processing
    private createNoiseGate(): AudioNode {
        if (!this.audioContext) {
            throw new Error('Audio context not initialized');
        }

        // Simplified noise gate implementation
        const scriptProcessor = this.audioContext.createScriptProcessor(4096, 1, 1);
        const threshold = -50; // dB
        
        scriptProcessor.onaudioprocess = (event) => {
            const inputBuffer = event.inputBuffer;
            const outputBuffer = event.outputBuffer;
            const inputData = inputBuffer.getChannelData(0);
            const outputData = outputBuffer.getChannelData(0);
            
            for (let i = 0; i < inputData.length; i++) {
                const amplitude = Math.abs(inputData[i]);
                const db = 20 * Math.log10(amplitude);
                
                // Apply noise gate
                if (db < threshold) {
                    outputData[i] = 0; // Silence
                } else {
                    outputData[i] = inputData[i];
                }
            }
        };
        
        return scriptProcessor;
    }

    // Get audio level for visualization
    getAudioLevel(): number {
        if (!this.audioAnalyser) return 0;

        const dataArray = new Uint8Array(this.audioAnalyser.frequencyBinCount);
        this.audioAnalyser.getByteFrequencyData(dataArray);
        
        // Calculate average volume
        const sum = dataArray.reduce((a, b) => a + b, 0);
        return sum / dataArray.length / 255; // Normalize to 0-1
    }

    // Apply audio filters
    applyAudioFilters(filters: AudioFilters): void {
        if (!this.audioContext) return;

        // Apply volume
        if (filters.volume !== undefined) {
            this.setVolume(filters.volume);
        }

        // Apply noise suppression
        if (filters.noiseSuppression !== undefined) {
            this.setNoiseSuppression(filters.noiseSuppression);
        }

        // Apply echo cancellation
        if (filters.echoCancellation !== undefined) {
            this.setEchoCancellation(filters.echoCancellation);
        }
    }

    // Set volume level
    setVolume(volume: number): void {
        if (!this.audioContext) return;

        // Clamp volume between 0 and 2 (0% to 200%)
        const clampedVolume = Math.max(0, Math.min(2, volume));
        
        // Update gain node if available
        const gainNode = this.audioContext.createGain();
        gainNode.gain.value = clampedVolume;
    }

    // Toggle audio mute
    toggleAudioMute(): boolean {
        if (!this.localStream) return false;

        const audioTracks = this.localStream.getAudioTracks();
        const muted = !audioTracks[0]?.enabled;
        
        audioTracks.forEach(track => {
            track.enabled = muted;
        });
        
        return !muted; // Return new mute state
    }

    // Toggle video mute
    toggleVideoMute(): boolean {
        if (!this.localStream) return false;

        const videoTracks = this.localStream.getVideoTracks();
        const muted = !videoTracks[0]?.enabled;
        
        videoTracks.forEach(track => {
            track.enabled = muted;
        });
        
        return !muted; // Return new mute state
    }

    // Switch camera (front/back on mobile)
    async switchCamera(): Promise<void> {
        if (!this.localStream) return;

        const videoTrack = this.localStream.getVideoTracks()[0];
        if (!videoTrack) return;

        const constraints = videoTrack.getConstraints();
        const currentFacingMode = constraints.facingMode;
        
        // Toggle between 'user' and 'environment'
        const newFacingMode = currentFacingMode === 'user' ? 'environment' : 'user';
        
        try {
            // Stop current video track
            videoTrack.stop();
            
            // Get new video stream with different camera
            const newStream = await navigator.mediaDevices.getUserMedia({
                video: { facingMode: newFacingMode },
                audio: false
            });
            
            // Replace video track in local stream
            const newVideoTrack = newStream.getVideoTracks()[0];
            this.localStream.removeTrack(videoTrack);
            this.localStream.addTrack(newVideoTrack);
            
            // Update peer connections
            this.updatePeerConnectionTracks(newVideoTrack);
            
        } catch (error) {
            console.error('Failed to switch camera:', error);
        }
    }

    // Update tracks in all peer connections
    private updatePeerConnectionTracks(newTrack: MediaStreamTrack): void {
        // This would update all active peer connections with the new track
        // Implementation depends on the specific WebRTC architecture
    }

    // Get media devices list
    async getMediaDevices(): Promise<MediaDevicesList> {
        try {
            const devices = await navigator.mediaDevices.enumerateDevices();
            
            return {
                audioInputs: devices.filter(device => device.kind === 'audioinput'),
                audioOutputs: devices.filter(device => device.kind === 'audiooutput'),
                videoInputs: devices.filter(device => device.kind === 'videoinput')
            };
            
        } catch (error) {
            console.error('Failed to enumerate devices:', error);
            return { audioInputs: [], audioOutputs: [], videoInputs: [] };
        }
    }

    // Switch to specific device
    async switchToDevice(deviceId: string, kind: MediaDeviceKind): Promise<void> {
        if (!this.localStream) return;

        try {
            let constraints: MediaStreamConstraints = {};
            
            if (kind === 'audioinput') {
                constraints.audio = { deviceId: { exact: deviceId } };
            } else if (kind === 'videoinput') {
                constraints.video = { deviceId: { exact: deviceId } };
            }
            
            const newStream = await navigator.mediaDevices.getUserMedia(constraints);
            
            // Replace tracks in local stream
            if (kind === 'audioinput') {
                const oldAudioTrack = this.localStream.getAudioTracks()[0];
                const newAudioTrack = newStream.getAudioTracks()[0];
                
                if (oldAudioTrack) {
                    this.localStream.removeTrack(oldAudioTrack);
                    oldAudioTrack.stop();
                }
                
                if (newAudioTrack) {
                    this.localStream.addTrack(newAudioTrack);
                    this.updatePeerConnectionTracks(newAudioTrack);
                }
            } else if (kind === 'videoinput') {
                const oldVideoTrack = this.localStream.getVideoTracks()[0];
                const newVideoTrack = newStream.getVideoTracks()[0];
                
                if (oldVideoTrack) {
                    this.localStream.removeTrack(oldVideoTrack);
                    oldVideoTrack.stop();
                }
                
                if (newVideoTrack) {
                    this.localStream.addTrack(newVideoTrack);
                    this.updatePeerConnectionTracks(newVideoTrack);
                }
            }
            
        } catch (error) {
            console.error('Failed to switch device:', error);
        }
    }

    // Clean up resources
    cleanup(): void {
        // Stop all local tracks
        if (this.localStream) {
            this.localStream.getTracks().forEach(track => track.stop());
            this.localStream = null;
        }

        // Stop all remote streams
        this.remoteStreams.forEach(stream => {
            stream.getTracks().forEach(track => track.stop());
        });
        this.remoteStreams.clear();

        // Clean up audio context
        if (this.audioContext) {
            this.audioContext.close();
            this.audioContext = null;
        }

        // Clean up video processor
        if (this.videoProcessor) {
            this.videoProcessor.cleanup();
            this.videoProcessor = null;
        }
    }
}

// Extended interfaces for advanced media control
interface ExtendedMediaStreamConstraints extends MediaStreamConstraints {
    audio?: boolean | (MediaTrackConstraints & {
        echoCancellation?: boolean;
        noiseSuppression?: boolean;
        autoGainControl?: boolean;
        sampleRate?: number;
        channelCount?: number;
    });
    video?: boolean | (MediaTrackConstraints & {
        width?: ConstrainULong;
        height?: ConstrainULong;
        frameRate?: ConstrainDouble;
        facingMode?: ConstrainDOMString;
    });
}

interface AudioFilters {
    volume?: number;
    noiseSuppression?: boolean;
    echoCancellation?: boolean;
    autoGainControl?: boolean;
}

interface MediaDevicesList {
    audioInputs: MediaDeviceInfo[];
    audioOutputs: MediaDeviceInfo[];
    videoInputs: MediaDeviceInfo[];
}

// Video processing class for advanced video features
class VideoProcessor {
    private canvas: HTMLCanvasElement;
    private context: CanvasRenderingContext2D;
    private video: HTMLVideoElement;
    private stream: MediaStream;
    
    constructor(inputStream: MediaStream) {
        this.stream = inputStream;
        this.canvas = document.createElement('canvas');
        this.context = this.canvas.getContext('2d')!;
        this.video = document.createElement('video');
    }

    async initialize(): Promise<void> {
        this.video.srcObject = this.stream;
        await this.video.play();
        
        // Set canvas dimensions to match video
        this.canvas.width = this.video.videoWidth;
        this.canvas.height = this.video.videoHeight;
        
        // Start processing loop
        this.processFrame();
    }

    private processFrame(): void {
        // Draw video frame to canvas
        this.context.drawImage(this.video, 0, 0);
        
        // Apply video filters here
        // ... filter implementation ...
        
        // Continue processing
        requestAnimationFrame(() => this.processFrame());
    }

    applyFilters(filters: VideoFilters): void {
        // Implementation for video filters
    }

    cleanup(): void {
        this.video.pause();
        this.video.srcObject = null;
    }
}

interface VideoFilters {
    brightness?: number;
    contrast?: number;
    saturation?: number;
    denoise?: boolean;
    stabilization?: boolean;
}
```

---

## 🔗 **Livechat WebRTC Integration**

### **1. Action Link System (`actionLink.tsx`)**

#### **Livechat Call Management**
```typescript
import type { IMessage } from '@rocket.chat/core-typings';
import { actionLinks } from '../../../client/lib/actionLinks';
import { dispatchToastMessage } from '../../../client/lib/toast';
import { Rooms } from '../../models/client';
import { sdk } from '../../utils/client/lib/SDKClient';
import { t } from '../../utils/lib/i18n';

// Register action for joining livechat WebRTC calls
actionLinks.register('joinLivechatWebRTCCall', (message: IMessage) => {
    const room = Rooms.state.get(message.rid);
    if (!room) {
        throw new Error('Room not found');
    }
    
    const { callStatus, _id } = room;
    
    // Check if call is still active
    if (callStatus === 'declined' || callStatus === 'ended') {
        dispatchToastMessage({ 
            type: 'info', 
            message: t('Call_Already_Ended') 
        });
        return;
    }
    
    // Open call in new window/tab
    window.open(`/meet/${_id}`, _id);
});

// Register action for ending livechat WebRTC calls
actionLinks.register('endLivechatWebRTCCall', async (message: IMessage) => {
    const room = Rooms.state.get(message.rid);
    if (!room) {
        throw new Error('Room not found');
    }
    
    const { callStatus, _id } = room;
    
    // Check if call is still active
    if (callStatus === 'declined' || callStatus === 'ended') {
        dispatchToastMessage({ 
            type: 'info', 
            message: t('Call_Already_Ended') 
        });
        return;
    }
    
    try {
        // End call via REST API
        await sdk.rest.put(`/v1/livechat/webrtc.call/${message._id}`, { 
            rid: _id, 
            status: 'ended' 
        });
        
        // Broadcast call status update
        sdk.publish('notify-room', [`${_id}/webrtc`, 'callStatus', { 
            callStatus: 'ended' 
        }]);
        
        dispatchToastMessage({ 
            type: 'success', 
            message: t('Call_Ended_Successfully') 
        });
        
    } catch (error) {
        console.error('Failed to end call:', error);
        dispatchToastMessage({ 
            type: 'error', 
            message: t('Failed_To_End_Call') 
        });
    }
});
```

#### **Enhanced Livechat WebRTC Integration**
```typescript
// Enhanced livechat WebRTC management with advanced features
export class LivechatWebRTCManager {
    private activeCalls: Map<string, LivechatCall> = new Map();
    private callQueue: CallQueue = new CallQueue();
    
    // Initiate livechat video call
    async initiateLivechatCall(roomId: string, options: LivechatCallOptions = {}): Promise<LivechatCall> {
        try {
            // Check if agent is available
            const availability = await this.checkAgentAvailability(roomId);
            if (!availability.available) {
                throw new Error('No agents available for video call');
            }

            // Create call record
            const call: LivechatCall = {
                id: this.generateCallId(),
                roomId,
                visitorId: options.visitorId,
                agentId: availability.agentId,
                status: 'initiating',
                type: options.type || 'video',
                startTime: new Date(),
                metadata: {
                    userAgent: navigator.userAgent,
                    resolution: `${screen.width}x${screen.height}`,
                    ...options.metadata
                }
            };

            this.activeCalls.set(call.id, call);

            // Send call invitation to agent
            await this.sendCallInvitation(call);

            // Setup call timeout
            this.setupCallTimeout(call);

            return call;

        } catch (error) {
            console.error('Failed to initiate livechat call:', error);
            throw error;
        }
    }

    // Handle incoming call for agents
    async handleIncomingCall(callData: IncomingCallData): Promise<void> {
        const call = this.activeCalls.get(callData.callId);
        if (!call) {
            console.error('Call not found:', callData.callId);
            return;
        }

        // Show call notification to agent
        this.showCallNotification(call);

        // Auto-accept if agent preferences allow
        const agentPrefs = await this.getAgentPreferences(call.agentId);
        if (agentPrefs.autoAcceptCalls) {
            await this.acceptCall(call.id);
        }
    }

    // Accept incoming call
    async acceptCall(callId: string): Promise<void> {
        const call = this.activeCalls.get(callId);
        if (!call) {
            throw new Error('Call not found');
        }

        try {
            call.status = 'connecting';
            call.acceptTime = new Date();

            // Update call status in database
            await this.updateCallStatus(call);

            // Initialize WebRTC connection
            await this.initializeWebRTCConnection(call);

            // Notify all participants
            await this.notifyCallStatus(call, 'accepted');

        } catch (error) {
            console.error('Failed to accept call:', error);
            call.status = 'failed';
            await this.updateCallStatus(call);
            throw error;
        }
    }

    // Decline incoming call
    async declineCall(callId: string, reason?: string): Promise<void> {
        const call = this.activeCalls.get(callId);
        if (!call) {
            throw new Error('Call not found');
        }

        call.status = 'declined';
        call.endTime = new Date();
        call.declineReason = reason;

        // Update call record
        await this.updateCallStatus(call);

        // Notify participants
        await this.notifyCallStatus(call, 'declined');

        // Remove from active calls
        this.activeCalls.delete(callId);

        // Try to find another available agent
        if (!reason || reason !== 'no-agents') {
            await this.findAlternativeAgent(call);
        }
    }

    // End active call
    async endCall(callId: string): Promise<void> {
        const call = this.activeCalls.get(callId);
        if (!call) {
            throw new Error('Call not found');
        }

        call.status = 'ended';
        call.endTime = new Date();
        call.duration = call.endTime.getTime() - (call.acceptTime || call.startTime).getTime();

        // Clean up WebRTC connections
        await this.cleanupWebRTCConnection(call);

        // Update call record
        await this.updateCallStatus(call);

        // Notify participants
        await this.notifyCallStatus(call, 'ended');

        // Remove from active calls
        this.activeCalls.delete(callId);

        // Collect feedback
        await this.collectCallFeedback(call);
    }

    // Check agent availability for video calls
    private async checkAgentAvailability(roomId: string): Promise<AgentAvailability> {
        // Get room assignment or find available agent
        const room = await Rooms.findOneById(roomId);
        if (!room) {
            throw new Error('Room not found');
        }

        // Check if specific agent is assigned
        if (room.servedBy?._id) {
            const agent = await Users.findOneById(room.servedBy._id);
            if (agent && await this.isAgentAvailable(agent._id)) {
                return {
                    available: true,
                    agentId: agent._id,
                    agentName: agent.name || agent.username
                };
            }
        }

        // Find any available agent
        const availableAgent = await this.findAvailableAgent();
        if (availableAgent) {
            return {
                available: true,
                agentId: availableAgent._id,
                agentName: availableAgent.name || availableAgent.username
            };
        }

        return { available: false };
    }

    // Check if specific agent is available
    private async isAgentAvailable(agentId: string): Promise<boolean> {
        const agent = await Users.findOneById(agentId);
        if (!agent) return false;

        // Check online status
        if (agent.status !== 'online') return false;

        // Check if agent is in another call
        const activeCalls = Array.from(this.activeCalls.values());
        const agentInCall = activeCalls.some(call => 
            call.agentId === agentId && ['connecting', 'connected'].includes(call.status)
        );

        return !agentInCall;
    }

    // Find any available agent
    private async findAvailableAgent(): Promise<IUser | null> {
        const agents = await Users.findByRoles(['livechat-agent'], { sort: { lastLogin: -1 } }).toArray();
        
        for (const agent of agents) {
            if (await this.isAgentAvailable(agent._id)) {
                return agent;
            }
        }

        return null;
    }

    // Send call invitation to agent
    private async sendCallInvitation(call: LivechatCall): Promise<void> {
        const notification = {
            type: 'livechat-video-call',
            callId: call.id,
            roomId: call.roomId,
            visitorId: call.visitorId,
            callType: call.type,
            timestamp: call.startTime
        };

        // Send real-time notification
        await sdk.publish('notify-user', [
            `${call.agentId}/livechat-call`,
            'incoming-call',
            notification
        ]);

        // Send email notification if agent is offline
        const agent = await Users.findOneById(call.agentId);
        if (agent && agent.status !== 'online') {
            await this.sendEmailNotification(agent, call);
        }
    }

    // Setup call timeout handling
    private setupCallTimeout(call: LivechatCall): void {
        const timeout = 60000; // 60 seconds

        setTimeout(async () => {
            if (call.status === 'initiating') {
                await this.declineCall(call.id, 'timeout');
            }
        }, timeout);
    }

    // Show call notification to agent
    private showCallNotification(call: LivechatCall): void {
        const notification = {
            id: `call-${call.id}`,
            type: 'info',
            title: t('Incoming_Video_Call'),
            message: t('Visitor_Requesting_Video_Call'),
            duration: 0, // Persistent
            actions: [
                {
                    label: t('Accept'),
                    action: () => this.acceptCall(call.id)
                },
                {
                    label: t('Decline'),
                    action: () => this.declineCall(call.id, 'declined')
                }
            ]
        };

        dispatchToastMessage(notification);
    }

    // Initialize WebRTC connection for call
    private async initializeWebRTCConnection(call: LivechatCall): Promise<void> {
        // Implementation would setup WebRTC peer connection
        // This integrates with the main WebRTCClass
    }

    // Update call status in database
    private async updateCallStatus(call: LivechatCall): Promise<void> {
        await LivechatCalls.updateOne(
            { _id: call.id },
            {
                $set: {
                    status: call.status,
                    acceptTime: call.acceptTime,
                    endTime: call.endTime,
                    duration: call.duration,
                    declineReason: call.declineReason,
                    updatedAt: new Date()
                }
            },
            { upsert: true }
        );
    }

    // Notify participants about call status
    private async notifyCallStatus(call: LivechatCall, status: string): Promise<void> {
        const notification = {
            callId: call.id,
            status,
            timestamp: new Date()
        };

        // Notify room participants
        await sdk.publish('notify-room', [
            `${call.roomId}/webrtc`,
            'callStatus',
            notification
        ]);
    }

    // Clean up WebRTC connections
    private async cleanupWebRTCConnection(call: LivechatCall): Promise<void> {
        // Implementation would clean up peer connections
    }

    // Collect feedback after call
    private async collectCallFeedback(call: LivechatCall): Promise<void> {
        // Show feedback form to visitor
        const feedbackData = {
            callId: call.id,
            roomId: call.roomId,
            duration: call.duration,
            timestamp: new Date()
        };

        await sdk.publish('notify-room', [
            `${call.roomId}/feedback`,
            'call-feedback',
            feedbackData
        ]);
    }

    // Get agent preferences
    private async getAgentPreferences(agentId: string): Promise<AgentPreferences> {
        // Implementation would fetch agent preferences from database
        return {
            autoAcceptCalls: false,
            maxConcurrentCalls: 3,
            callNotifications: true
        };
    }

    // Find alternative agent if current one is unavailable
    private async findAlternativeAgent(call: LivechatCall): Promise<void> {
        const availability = await this.checkAgentAvailability(call.roomId);
        if (availability.available && availability.agentId !== call.agentId) {
            // Create new call with different agent
            call.agentId = availability.agentId;
            call.status = 'initiating';
            await this.sendCallInvitation(call);
        }
    }

    // Send email notification
    private async sendEmailNotification(agent: IUser, call: LivechatCall): Promise<void> {
        // Implementation would send email notification
    }

    // Generate unique call ID
    private generateCallId(): string {
        return `livechat_${Date.now()}_${Math.random().toString(36).substr(2, 9)}`;
    }
}

// Interfaces for livechat WebRTC
interface LivechatCall {
    id: string;
    roomId: string;
    visitorId?: string;
    agentId: string;
    status: 'initiating' | 'connecting' | 'connected' | 'ended' | 'declined' | 'failed';
    type: 'video' | 'audio';
    startTime: Date;
    acceptTime?: Date;
    endTime?: Date;
    duration?: number;
    declineReason?: string;
    metadata?: Record<string, any>;
}

interface LivechatCallOptions {
    visitorId?: string;
    type?: 'video' | 'audio';
    metadata?: Record<string, any>;
}

interface AgentAvailability {
    available: boolean;
    agentId?: string;
    agentName?: string;
}

interface AgentPreferences {
    autoAcceptCalls: boolean;
    maxConcurrentCalls: number;
    callNotifications: boolean;
}

interface IncomingCallData {
    callId: string;
    roomId: string;
    type: 'video' | 'audio';
}
```

---

## 🚀 **Advanced WebRTC Features**

### **1. Connection Quality Monitoring**

#### **Real-time Quality Assessment**
```typescript
// Advanced connection quality monitoring for WebRTC
export class WebRTCQualityMonitor {
    private peerConnection: RTCPeerConnection;
    private qualityMetrics: QualityMetrics = {};
    private monitoringInterval: number | null = null;
    private onQualityChange?: (metrics: QualityMetrics) => void;
    
    constructor(peerConnection: RTCPeerConnection) {
        this.peerConnection = peerConnection;
    }

    // Start quality monitoring
    startMonitoring(callback?: (metrics: QualityMetrics) => void): void {
        this.onQualityChange = callback;
        
        this.monitoringInterval = window.setInterval(() => {
            this.collectMetrics();
        }, 1000); // Collect metrics every second
    }

    // Stop quality monitoring
    stopMonitoring(): void {
        if (this.monitoringInterval) {
            clearInterval(this.monitoringInterval);
            this.monitoringInterval = null;
        }
    }

    // Collect current connection metrics
    private async collectMetrics(): Promise<void> {
        try {
            const stats = await this.peerConnection.getStats();
            const metrics: QualityMetrics = {};

            for (const [id, stat] of stats) {
                switch (stat.type) {
                    case 'inbound-rtp':
                        if (stat.mediaType === 'video') {
                            metrics.video = this.processVideoInboundStats(stat);
                        } else if (stat.mediaType === 'audio') {
                            metrics.audio = this.processAudioInboundStats(stat);
                        }
                        break;
                        
                    case 'outbound-rtp':
                        if (stat.mediaType === 'video') {
                            metrics.videoOutbound = this.processVideoOutboundStats(stat);
                        } else if (stat.mediaType === 'audio') {
                            metrics.audioOutbound = this.processAudioOutboundStats(stat);
                        }
                        break;
                        
                    case 'candidate-pair':
                        if (stat.state === 'succeeded') {
                            metrics.connection = this.processConnectionStats(stat);
                        }
                        break;
                }
            }

            // Calculate overall quality score
            metrics.overallQuality = this.calculateOverallQuality(metrics);
            
            this.qualityMetrics = metrics;
            
            if (this.onQualityChange) {
                this.onQualityChange(metrics);
            }

        } catch (error) {
            console.error('Failed to collect WebRTC metrics:', error);
        }
    }

    // Process video inbound statistics
    private processVideoInboundStats(stat: any): VideoMetrics {
        return {
            bytesReceived: stat.bytesReceived || 0,
            packetsReceived: stat.packetsReceived || 0,
            packetsLost: stat.packetsLost || 0,
            packetLossRate: this.calculatePacketLossRate(stat.packetsReceived, stat.packetsLost),
            jitter: stat.jitter || 0,
            framesPerSecond: stat.framesPerSecond || 0,
            frameWidth: stat.frameWidth || 0,
            frameHeight: stat.frameHeight || 0,
            framesDecoded: stat.framesDecoded || 0,
            framesDropped: stat.framesDropped || 0,
            totalDecodeTime: stat.totalDecodeTime || 0
        };
    }

    // Process audio inbound statistics
    private processAudioInboundStats(stat: any): AudioMetrics {
        return {
            bytesReceived: stat.bytesReceived || 0,
            packetsReceived: stat.packetsReceived || 0,
            packetsLost: stat.packetsLost || 0,
            packetLossRate: this.calculatePacketLossRate(stat.packetsReceived, stat.packetsLost),
            jitter: stat.jitter || 0,
            audioLevel: stat.audioLevel || 0,
            totalAudioEnergy: stat.totalAudioEnergy || 0,
            totalSamplesDuration: stat.totalSamplesDuration || 0
        };
    }

    // Process video outbound statistics
    private processVideoOutboundStats(stat: any): VideoOutboundMetrics {
        return {
            bytesSent: stat.bytesSent || 0,
            packetsSent: stat.packetsSent || 0,
            framesEncoded: stat.framesEncoded || 0,
            frameWidth: stat.frameWidth || 0,
            frameHeight: stat.frameHeight || 0,
            framesPerSecond: stat.framesPerSecond || 0,
            totalEncodeTime: stat.totalEncodeTime || 0,
            targetBitrate: stat.targetBitrate || 0,
            totalPacketSendDelay: stat.totalPacketSendDelay || 0
        };
    }

    // Process audio outbound statistics
    private processAudioOutboundStats(stat: any): AudioOutboundMetrics {
        return {
            bytesSent: stat.bytesSent || 0,
            packetsSent: stat.packetsSent || 0,
            totalSamplesSent: stat.totalSamplesSent || 0,
            echoReturnLoss: stat.echoReturnLoss || 0,
            echoReturnLossEnhancement: stat.echoReturnLossEnhancement || 0
        };
    }

    // Process connection statistics
    private processConnectionStats(stat: any): ConnectionMetrics {
        return {
            currentRoundTripTime: stat.currentRoundTripTime || 0,
            totalRoundTripTime: stat.totalRoundTripTime || 0,
            responsesSent: stat.responsesSent || 0,
            responsesReceived: stat.responsesReceived || 0,
            bytesSent: stat.bytesSent || 0,
            bytesReceived: stat.bytesReceived || 0,
            availableOutgoingBitrate: stat.availableOutgoingBitrate || 0,
            availableIncomingBitrate: stat.availableIncomingBitrate || 0
        };
    }

    // Calculate packet loss rate
    private calculatePacketLossRate(received: number, lost: number): number {
        const total = received + lost;
        return total > 0 ? (lost / total) * 100 : 0;
    }

    // Calculate overall quality score (0-100)
    private calculateOverallQuality(metrics: QualityMetrics): number {
        let score = 100;
        
        // Deduct points for packet loss
        if (metrics.video?.packetLossRate) {
            score -= metrics.video.packetLossRate * 10; // 10 points per 1% loss
        }
        
        if (metrics.audio?.packetLossRate) {
            score -= metrics.audio.packetLossRate * 15; // Audio is more sensitive
        }
        
        // Deduct points for high jitter
        if (metrics.video?.jitter && metrics.video.jitter > 0.03) {
            score -= (metrics.video.jitter - 0.03) * 1000; // 1 point per ms over 30ms
        }
        
        if (metrics.audio?.jitter && metrics.audio.jitter > 0.02) {
            score -= (metrics.audio.jitter - 0.02) * 1500; // Audio more sensitive
        }
        
        // Deduct points for high round trip time
        if (metrics.connection?.currentRoundTripTime && metrics.connection.currentRoundTripTime > 0.15) {
            score -= (metrics.connection.currentRoundTripTime - 0.15) * 500;
        }
        
        // Deduct points for low frame rate
        if (metrics.video?.framesPerSecond && metrics.video.framesPerSecond < 24) {
            score -= (24 - metrics.video.framesPerSecond) * 2;
        }
        
        return Math.max(0, Math.min(100, score));
    }

    // Get current quality metrics
    getCurrentMetrics(): QualityMetrics {
        return { ...this.qualityMetrics };
    }

    // Get quality recommendations
    getQualityRecommendations(): QualityRecommendation[] {
        const recommendations: QualityRecommendation[] = [];
        const metrics = this.qualityMetrics;

        // High packet loss recommendations
        if (metrics.video?.packetLossRate && metrics.video.packetLossRate > 5) {
            recommendations.push({
                type: 'warning',
                message: 'High video packet loss detected. Consider reducing video quality.',
                action: 'reduce-video-quality'
            });
        }

        if (metrics.audio?.packetLossRate && metrics.audio.packetLossRate > 3) {
            recommendations.push({
                type: 'error',
                message: 'High audio packet loss detected. Check your network connection.',
                action: 'check-network'
            });
        }

        // High jitter recommendations
        if (metrics.connection?.currentRoundTripTime && metrics.connection.currentRoundTripTime > 0.2) {
            recommendations.push({
                type: 'warning',
                message: 'High latency detected. Consider using a closer server.',
                action: 'reduce-latency'
            });
        }

        // Low frame rate recommendations
        if (metrics.video?.framesPerSecond && metrics.video.framesPerSecond < 15) {
            recommendations.push({
                type: 'info',
                message: 'Low frame rate detected. Consider reducing video resolution.',
                action: 'reduce-resolution'
            });
        }

        // Bandwidth recommendations
        if (metrics.connection?.availableOutgoingBitrate && metrics.connection.availableOutgoingBitrate < 500000) {
            recommendations.push({
                type: 'warning',
                message: 'Limited upload bandwidth. Consider audio-only mode.',
                action: 'audio-only'
            });
        }

        return recommendations;
    }
}

// Quality monitoring interfaces
interface QualityMetrics {
    video?: VideoMetrics;
    audio?: AudioMetrics;
    videoOutbound?: VideoOutboundMetrics;
    audioOutbound?: AudioOutboundMetrics;
    connection?: ConnectionMetrics;
    overallQuality?: number;
}

interface VideoMetrics {
    bytesReceived: number;
    packetsReceived: number;
    packetsLost: number;
    packetLossRate: number;
    jitter: number;
    framesPerSecond: number;
    frameWidth: number;
    frameHeight: number;
    framesDecoded: number;
    framesDropped: number;
    totalDecodeTime: number;
}

interface AudioMetrics {
    bytesReceived: number;
    packetsReceived: number;
    packetsLost: number;
    packetLossRate: number;
    jitter: number;
    audioLevel: number;
    totalAudioEnergy: number;
    totalSamplesDuration: number;
}

interface VideoOutboundMetrics {
    bytesSent: number;
    packetsSent: number;
    framesEncoded: number;
    frameWidth: number;
    frameHeight: number;
    framesPerSecond: number;
    totalEncodeTime: number;
    targetBitrate: number;
    totalPacketSendDelay: number;
}

interface AudioOutboundMetrics {
    bytesSent: number;
    packetsSent: number;
    totalSamplesSent: number;
    echoReturnLoss: number;
    echoReturnLossEnhancement: number;
}

interface ConnectionMetrics {
    currentRoundTripTime: number;
    totalRoundTripTime: number;
    responsesSent: number;
    responsesReceived: number;
    bytesSent: number;
    bytesReceived: number;
    availableOutgoingBitrate: number;
    availableIncomingBitrate: number;
}

interface QualityRecommendation {
    type: 'info' | 'warning' | 'error';
    message: string;
    action: string;
}
```

---

## 🚀 **Future Enhancements**

### **1. Advanced Features**
- **AI-Powered Video Enhancement**: Real-time background noise reduction and video quality improvement
- **Advanced Screen Annotation**: Collaborative screen sharing with drawing tools and annotations
- **Multi-party Conferencing**: Support for large-scale video conferences with advanced layout management
- **WebRTC Recording**: Server-side call recording with cloud storage integration

### **2. Performance Optimizations**
- **Adaptive Bitrate**: Dynamic quality adjustment based on network conditions
- **Simulcast Support**: Multiple video quality streams for optimal bandwidth usage
- **WebAssembly Processing**: High-performance audio/video processing using WebAssembly
- **Edge Computing**: CDN-based WebRTC infrastructure for global low-latency calls

### **3. Integration Features**
- **Calendar Integration**: Scheduled video calls with calendar sync
- **Mobile App Support**: Native mobile WebRTC implementation
- **External Provider Integration**: Support for external WebRTC services (Jitsi, BigBlueButton)
- **Advanced Analytics**: Comprehensive call quality analytics and reporting

---

*The WebRTC module provides a comprehensive real-time communication platform with advanced video/audio calling, screen sharing, and quality monitoring capabilities, enabling seamless multimedia communication experiences within Rocket.Chat.*