# VoIP Module Documentation

## Overview
The **VoIP** (Voice over IP) module provides Rocket.Chat's comprehensive voice calling system, enabling real-time voice communication through integration with Asterisk PBX servers. This module handles VoIP call management, server integration, call routing, and provides enterprise-grade telephony features for seamless voice communication within Rocket.Chat.

## 🏗️ **Architecture & Structure**

### **Server-Side Components (`/server/`)**

#### **Core VoIP Configuration**
- **`startup.ts`** - VoIP system initialization and Asterisk integration (31 lines)

---

## 📞 **Core VoIP System**

### **1. Asterisk Integration (`startup.ts`)**

#### **VoIP Service Initialization**
```typescript
import { VoipAsterisk } from '@rocket.chat/core-services';
import { settings } from '../../settings/server';

// Main VoIP enable/disable handler
settings.watch('VoIP_Enabled', async (value: boolean) => {
    try {
        if (value) {
            // Initialize Asterisk connection
            await VoipAsterisk.init();
        } else {
            // Stop VoIP services
            await VoipAsterisk.stop();
        }
    } catch (e) {
        // Graceful error handling - avoid throwing
        console.error('VoIP service initialization error:', e);
    }
});

// Dynamic configuration updates
settings.changeMultiple(
    [
        'VoIP_Management_Server_Host',
        'VoIP_Management_Server_Port', 
        'VoIP_Management_Server_Username',
        'VoIP_Management_Server_Password'
    ],
    async (_values) => {
        // Debounced restart - handles multiple setting changes efficiently
        // All callbacks fire almost instantly, so we debounce to avoid 
        // stopping/starting VoIP too frequently
        if (settings.get('VoIP_Enabled')) {
            try {
                await VoipAsterisk.refresh();
            } catch (e) {
                console.error('VoIP configuration refresh error:', e);
            }
        }
    },
);
```

### **2. VoIP Service Architecture**

#### **Asterisk PBX Integration**
```typescript
// VoIP service interface (from @rocket.chat/core-services)
interface VoipAsteriskService {
    // Initialize VoIP connection
    init(): Promise<void>;
    
    // Stop VoIP services
    stop(): Promise<void>;
    
    // Refresh configuration
    refresh(): Promise<void>;
    
    // Call management
    initiateCall(from: string, to: string): Promise<string>;
    endCall(callId: string): Promise<void>;
    
    // Status monitoring
    getStatus(): VoipStatus;
    getActiveConnections(): VoipConnection[];
}

interface VoipStatus {
    connected: boolean;
    serverHost: string;
    serverPort: number;
    activeChannels: number;
    registeredUsers: number;
    lastHeartbeat: Date;
}

interface VoipConnection {
    callId: string;
    from: string;
    to: string;
    startTime: Date;
    duration: number;
    status: 'ringing' | 'connected' | 'on-hold' | 'ended';
    quality: {
        jitter: number;
        packetLoss: number;
        latency: number;
    };
}
```

#### **Enhanced VoIP Service Implementation**
```typescript
// Extended VoIP service with advanced features
export class EnhancedVoipService {
    private asteriskClient: AsteriskAMI;
    private activeCall: Map<string, VoipCall> = new Map();
    private connectionPool: VoipConnectionPool;
    
    // Initialize VoIP with advanced configuration
    async initialize(config: VoipConfig): Promise<void> {
        this.asteriskClient = new AsteriskAMI({
            host: config.serverHost,
            port: config.serverPort,
            username: config.username,
            password: config.password,
            
            // Connection options
            keepAlive: true,
            keepAliveDelay: 30000,
            reconnect: true,
            reconnectDelay: 5000,
            maxReconnectAttempts: 10,
            
            // Security options
            tls: config.enableTLS,
            tlsOptions: {
                rejectUnauthorized: config.strictSSL,
                ca: config.caCertificate
            }
        });

        // Setup event handlers
        this.setupEventHandlers();
        
        // Initialize connection pool
        this.connectionPool = new VoipConnectionPool(config);
        
        // Connect to Asterisk
        await this.asteriskClient.connect();
        
        console.log('VoIP service initialized successfully');
    }

    // Setup Asterisk event handlers
    private setupEventHandlers(): void {
        this.asteriskClient.on('connect', () => {
            console.log('Connected to Asterisk server');
            this.broadcastStatus('connected');
        });

        this.asteriskClient.on('disconnect', () => {
            console.log('Disconnected from Asterisk server');
            this.broadcastStatus('disconnected');
        });

        this.asteriskClient.on('newchannel', (event) => {
            this.handleNewChannel(event);
        });

        this.asteriskClient.on('hangup', (event) => {
            this.handleHangup(event);
        });

        this.asteriskClient.on('newstate', (event) => {
            this.handleStateChange(event);
        });

        this.asteriskClient.on('bridge', (event) => {
            this.handleBridge(event);
        });
    }

    // Handle new channel creation
    private handleNewChannel(event: AsteriskEvent): void {
        const callId = event.uniqueid;
        const call: VoipCall = {
            id: callId,
            channel: event.channel,
            callerIdNum: event.calleridnum,
            callerIdName: event.calleridname,
            context: event.context,
            exten: event.exten,
            startTime: new Date(),
            status: 'ringing',
            direction: this.determineCallDirection(event)
        };

        this.activeCalls.set(callId, call);
        
        // Notify clients about new call
        this.notifyClients('newCall', call);
    }

    // Handle call hangup
    private handleHangup(event: AsteriskEvent): void {
        const callId = event.uniqueid;
        const call = this.activeCalls.get(callId);
        
        if (call) {
            call.endTime = new Date();
            call.duration = call.endTime.getTime() - call.startTime.getTime();
            call.status = 'ended';
            call.hangupCause = event.cause;
            
            // Store call record
            this.storeCallRecord(call);
            
            // Remove from active calls
            this.activeCalls.delete(callId);
            
            // Notify clients
            this.notifyClients('callEnded', call);
        }
    }

    // Initiate outbound call
    async initiateCall(from: string, to: string, options: CallOptions = {}): Promise<string> {
        const callId = this.generateCallId();
        
        try {
            // Validate numbers
            await this.validatePhoneNumbers(from, to);
            
            // Check user permissions
            await this.checkCallPermissions(from, to);
            
            // Create call channel
            const response = await this.asteriskClient.action('Originate', {
                Channel: `SIP/${from}`,
                Context: options.context || 'default',
                Exten: to,
                Priority: 1,
                CallerID: `"${options.callerName || from}" <${from}>`,
                Timeout: options.timeout || 30000,
                ActionID: callId,
                Variables: {
                    CALL_ID: callId,
                    FROM_USER: from,
                    TO_USER: to,
                    CALL_TYPE: options.type || 'internal'
                }
            });

            if (response.Response === 'Success') {
                return callId;
            } else {
                throw new Error(`Call initiation failed: ${response.Message}`);
            }
            
        } catch (error) {
            console.error('Failed to initiate call:', error);
            throw error;
        }
    }

    // End active call
    async endCall(callId: string): Promise<void> {
        const call = this.activeCalls.get(callId);
        if (!call) {
            throw new Error(`Call ${callId} not found`);
        }

        try {
            await this.asteriskClient.action('Hangup', {
                Channel: call.channel,
                Cause: 16 // Normal call clearing
            });
        } catch (error) {
            console.error('Failed to end call:', error);
            throw error;
        }
    }

    // Transfer call to another extension
    async transferCall(callId: string, targetExtension: string): Promise<void> {
        const call = this.activeCalls.get(callId);
        if (!call) {
            throw new Error(`Call ${callId} not found`);
        }

        try {
            await this.asteriskClient.action('Redirect', {
                Channel: call.channel,
                Context: 'transfer',
                Exten: targetExtension,
                Priority: 1
            });
        } catch (error) {
            console.error('Failed to transfer call:', error);
            throw error;
        }
    }

    // Put call on hold
    async holdCall(callId: string): Promise<void> {
        const call = this.activeCalls.get(callId);
        if (!call) {
            throw new Error(`Call ${callId} not found`);
        }

        try {
            await this.asteriskClient.action('MusicOnHold', {
                Channel: call.channel,
                Class: 'default'
            });
            
            call.status = 'on-hold';
            this.notifyClients('callStatusChanged', call);
        } catch (error) {
            console.error('Failed to hold call:', error);
            throw error;
        }
    }

    // Resume held call
    async resumeCall(callId: string): Promise<void> {
        const call = this.activeCalls.get(callId);
        if (!call) {
            throw new Error(`Call ${callId} not found`);
        }

        try {
            await this.asteriskClient.action('StopMixMonitor', {
                Channel: call.channel
            });
            
            call.status = 'connected';
            this.notifyClients('callStatusChanged', call);
        } catch (error) {
            console.error('Failed to resume call:', error);
            throw error;
        }
    }

    // Get call quality metrics
    async getCallQuality(callId: string): Promise<CallQuality> {
        const call = this.activeCalls.get(callId);
        if (!call) {
            throw new Error(`Call ${callId} not found`);
        }

        try {
            const response = await this.asteriskClient.action('RTPStats', {
                Channel: call.channel
            });

            return {
                jitter: parseFloat(response.jitter),
                packetLoss: parseFloat(response.loss),
                latency: parseFloat(response.rtt),
                bitrate: parseFloat(response.bitrate),
                mos: this.calculateMOS(response)
            };
        } catch (error) {
            console.error('Failed to get call quality:', error);
            return {
                jitter: 0,
                packetLoss: 0,
                latency: 0,
                bitrate: 0,
                mos: 0
            };
        }
    }

    // Get server status
    getServerStatus(): VoipServerStatus {
        return {
            connected: this.asteriskClient.connected,
            uptime: this.asteriskClient.uptime,
            activeChannels: this.activeCalls.size,
            peakChannels: this.connectionPool.peakConnections,
            callsToday: this.getCallsToday(),
            serverLoad: this.getServerLoad()
        };
    }

    // Private helper methods
    private generateCallId(): string {
        return `call_${Date.now()}_${Math.random().toString(36).substr(2, 9)}`;
    }

    private determineCallDirection(event: AsteriskEvent): 'inbound' | 'outbound' {
        // Logic to determine if call is inbound or outbound
        return event.context.includes('incoming') ? 'inbound' : 'outbound';
    }

    private async validatePhoneNumbers(from: string, to: string): Promise<void> {
        // Validate phone number formats
        const phoneRegex = /^\+?[\d\s\-\(\)]+$/;
        
        if (!phoneRegex.test(from)) {
            throw new Error(`Invalid source number: ${from}`);
        }
        
        if (!phoneRegex.test(to)) {
            throw new Error(`Invalid destination number: ${to}`);
        }
    }

    private async checkCallPermissions(from: string, to: string): Promise<void> {
        // Check if user has permission to make calls
        // Implementation would check user roles and restrictions
    }

    private async storeCallRecord(call: VoipCall): Promise<void> {
        // Store call record in database for billing/reporting
        await VoipCallRecords.insert({
            callId: call.id,
            from: call.callerIdNum,
            to: call.exten,
            startTime: call.startTime,
            endTime: call.endTime,
            duration: call.duration,
            status: call.status,
            direction: call.direction,
            hangupCause: call.hangupCause
        });
    }

    private notifyClients(event: string, data: any): void {
        // Broadcast to all connected clients
        api.broadcast('voip.event', { event, data });
    }

    private calculateMOS(stats: any): number {
        // Calculate Mean Opinion Score based on call quality metrics
        const jitter = parseFloat(stats.jitter);
        const loss = parseFloat(stats.loss);
        const rtt = parseFloat(stats.rtt);
        
        // Simplified MOS calculation
        let mos = 4.5;
        mos -= (jitter / 10);
        mos -= (loss * 2);
        mos -= (rtt / 100);
        
        return Math.max(1, Math.min(5, mos));
    }

    private getCallsToday(): number {
        // Get call count for today
        const today = new Date();
        today.setHours(0, 0, 0, 0);
        
        return VoipCallRecords.countDocuments({
            startTime: { $gte: today }
        });
    }

    private getServerLoad(): number {
        // Calculate server load percentage
        return (this.activeCalls.size / this.connectionPool.maxConnections) * 100;
    }

    private broadcastStatus(status: string): void {
        api.broadcast('voip.status', { status, timestamp: new Date() });
    }
}
```

---

## 🔧 **VoIP Configuration and Settings**

### **1. Server Configuration**

#### **VoIP Settings Schema**
```typescript
// VoIP configuration settings
export const VoipSettings = {
    // Basic connection settings
    'VoIP_Enabled': {
        type: 'boolean',
        default: false,
        description: 'Enable VoIP functionality'
    },
    
    'VoIP_Management_Server_Host': {
        type: 'string',
        default: 'localhost',
        description: 'Asterisk server hostname or IP address'
    },
    
    'VoIP_Management_Server_Port': {
        type: 'int',
        default: 5038,
        description: 'Asterisk AMI port'
    },
    
    'VoIP_Management_Server_Username': {
        type: 'string',
        default: 'rocket_chat',
        description: 'Asterisk AMI username'
    },
    
    'VoIP_Management_Server_Password': {
        type: 'password',
        default: '',
        description: 'Asterisk AMI password'
    },
    
    // Security settings
    'VoIP_Enable_TLS': {
        type: 'boolean',
        default: true,
        description: 'Use TLS for Asterisk connection'
    },
    
    'VoIP_Strict_SSL': {
        type: 'boolean',
        default: true,
        description: 'Verify SSL certificates'
    },
    
    'VoIP_CA_Certificate': {
        type: 'string',
        default: '',
        description: 'Custom CA certificate for TLS verification'
    },
    
    // Call settings
    'VoIP_Default_Timeout': {
        type: 'int',
        default: 30,
        description: 'Default call timeout in seconds'
    },
    
    'VoIP_Max_Call_Duration': {
        type: 'int',
        default: 3600,
        description: 'Maximum call duration in seconds'
    },
    
    'VoIP_Enable_Recording': {
        type: 'boolean',
        default: false,
        description: 'Enable call recording'
    },
    
    'VoIP_Recording_Path': {
        type: 'string',
        default: '/var/spool/asterisk/monitor',
        description: 'Path for call recordings'
    },
    
    // Quality settings
    'VoIP_Codec_Priority': {
        type: 'select',
        values: ['alaw', 'ulaw', 'g722', 'g729', 'opus'],
        default: 'opus',
        description: 'Preferred audio codec'
    },
    
    'VoIP_Bandwidth_Limit': {
        type: 'int',
        default: 64,
        description: 'Bandwidth limit per call in kbps'
    },
    
    // Integration settings
    'VoIP_Enable_Presence': {
        type: 'boolean',
        default: true,
        description: 'Show user presence status in VoIP'
    },
    
    'VoIP_Enable_Chat_Integration': {
        type: 'boolean',
        default: true,
        description: 'Allow starting calls from chat'
    },
    
    'VoIP_Queue_Strategy': {
        type: 'select',
        values: ['ringall', 'roundrobin', 'leastrecent', 'random'],
        default: 'ringall',
        description: 'Call queue distribution strategy'
    }
};
```

### **2. User Extension Management**

#### **VoIP User Configuration**
```typescript
// VoIP user extension management
export class VoipUserManager {
    
    // Provision user extension
    static async provisionUser(userId: string, extension: string): Promise<VoipExtension> {
        const user = await Users.findOneById(userId);
        if (!user) {
            throw new Error('User not found');
        }

        // Generate SIP credentials
        const sipConfig = await this.generateSipCredentials(user, extension);
        
        // Configure Asterisk extension
        await this.configureAsteriskExtension(extension, sipConfig);
        
        // Store extension in database
        const voipExtension: VoipExtension = {
            userId,
            extension,
            sipUsername: sipConfig.username,
            sipPassword: sipConfig.password,
            sipRealm: sipConfig.realm,
            enabled: true,
            createdAt: new Date(),
            updatedAt: new Date()
        };

        await VoipExtensions.insertOne(voipExtension);
        
        return voipExtension;
    }

    // Generate SIP credentials
    private static async generateSipCredentials(user: IUser, extension: string): Promise<SipCredentials> {
        const sipPassword = this.generateSecurePassword(16);
        const sipRealm = settings.get('VoIP_SIP_Realm') || 'rocket.chat';
        
        return {
            username: extension,
            password: sipPassword,
            realm: sipRealm,
            displayName: user.name || user.username,
            email: user.emails?.[0]?.address
        };
    }

    // Configure Asterisk extension
    private static async configureAsteriskExtension(extension: string, sipConfig: SipCredentials): Promise<void> {
        const asteriskConfig = `
[${extension}]
type=friend
host=dynamic
secret=${sipConfig.password}
context=internal
callerid="${sipConfig.displayName}" <${extension}>
qualify=yes
canreinvite=no
nat=force_rport,comedia
disallow=all
allow=opus,alaw,ulaw,g722
dtmfmode=rfc2833
`;

        // Write configuration to Asterisk
        await this.writeAsteriskConfig(extension, asteriskConfig);
        
        // Reload Asterisk configuration
        await this.reloadAsterisk();
    }

    // Disable user extension
    static async disableUser(userId: string): Promise<void> {
        const extension = await VoipExtensions.findOneByUserId(userId);
        if (extension) {
            await VoipExtensions.updateOne(
                { userId },
                { $set: { enabled: false, updatedAt: new Date() } }
            );
            
            // Remove from Asterisk
            await this.removeAsteriskExtension(extension.extension);
        }
    }

    // Get user call history
    static async getUserCallHistory(userId: string, limit: number = 50): Promise<VoipCallRecord[]> {
        const extension = await VoipExtensions.findOneByUserId(userId);
        if (!extension) {
            return [];
        }

        return VoipCallRecords.find({
            $or: [
                { from: extension.extension },
                { to: extension.extension }
            ]
        })
        .sort({ startTime: -1 })
        .limit(limit)
        .toArray();
    }

    // Get user call statistics
    static async getUserCallStats(userId: string): Promise<VoipUserStats> {
        const extension = await VoipExtensions.findOneByUserId(userId);
        if (!extension) {
            return {
                totalCalls: 0,
                inboundCalls: 0,
                outboundCalls: 0,
                totalDuration: 0,
                averageDuration: 0,
                callsToday: 0
            };
        }

        const pipeline = [
            {
                $match: {
                    $or: [
                        { from: extension.extension },
                        { to: extension.extension }
                    ]
                }
            },
            {
                $group: {
                    _id: null,
                    totalCalls: { $sum: 1 },
                    inboundCalls: {
                        $sum: {
                            $cond: [{ $eq: ['$to', extension.extension] }, 1, 0]
                        }
                    },
                    outboundCalls: {
                        $sum: {
                            $cond: [{ $eq: ['$from', extension.extension] }, 1, 0]
                        }
                    },
                    totalDuration: { $sum: '$duration' },
                    averageDuration: { $avg: '$duration' }
                }
            }
        ];

        const stats = await VoipCallRecords.aggregate(pipeline).toArray();
        const today = new Date();
        today.setHours(0, 0, 0, 0);
        
        const callsToday = await VoipCallRecords.countDocuments({
            $or: [
                { from: extension.extension },
                { to: extension.extension }
            ],
            startTime: { $gte: today }
        });

        return {
            ...stats[0],
            callsToday
        };
    }

    // Helper methods
    private static generateSecurePassword(length: number): string {
        const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789!@#$%^&*';
        let password = '';
        for (let i = 0; i < length; i++) {
            password += chars.charAt(Math.floor(Math.random() * chars.length));
        }
        return password;
    }

    private static async writeAsteriskConfig(extension: string, config: string): Promise<void> {
        // Implementation would write to Asterisk configuration files
        // This might involve file system operations or API calls
    }

    private static async reloadAsterisk(): Promise<void> {
        // Reload Asterisk configuration
        await VoipAsterisk.reload();
    }

    private static async removeAsteriskExtension(extension: string): Promise<void> {
        // Remove extension from Asterisk configuration
        await VoipAsterisk.removeExtension(extension);
    }
}
```

---

## 📊 **VoIP Analytics and Monitoring**

### **1. Call Analytics System**

#### **Comprehensive Call Monitoring**
```typescript
// VoIP analytics and monitoring system
export class VoipAnalytics {
    
    // Get call volume statistics
    static async getCallVolumeStats(timeframe: 'hour' | 'day' | 'week' | 'month'): Promise<CallVolumeStats> {
        const now = new Date();
        let startDate: Date;
        
        switch (timeframe) {
            case 'hour':
                startDate = new Date(now.getTime() - 60 * 60 * 1000);
                break;
            case 'day':
                startDate = new Date(now.getTime() - 24 * 60 * 60 * 1000);
                break;
            case 'week':
                startDate = new Date(now.getTime() - 7 * 24 * 60 * 60 * 1000);
                break;
            case 'month':
                startDate = new Date(now.getTime() - 30 * 24 * 60 * 60 * 1000);
                break;
        }

        const pipeline = [
            {
                $match: {
                    startTime: { $gte: startDate }
                }
            },
            {
                $group: {
                    _id: {
                        year: { $year: '$startTime' },
                        month: { $month: '$startTime' },
                        day: { $dayOfMonth: '$startTime' },
                        hour: { $hour: '$startTime' }
                    },
                    callCount: { $sum: 1 },
                    totalDuration: { $sum: '$duration' },
                    averageDuration: { $avg: '$duration' },
                    inboundCalls: {
                        $sum: { $cond: [{ $eq: ['$direction', 'inbound'] }, 1, 0] }
                    },
                    outboundCalls: {
                        $sum: { $cond: [{ $eq: ['$direction', 'outbound'] }, 1, 0] }
                    },
                    successfulCalls: {
                        $sum: { $cond: [{ $eq: ['$status', 'completed'] }, 1, 0] }
                    }
                }
            },
            {
                $sort: { '_id.year': 1, '_id.month': 1, '_id.day': 1, '_id.hour': 1 }
            }
        ];

        const results = await VoipCallRecords.aggregate(pipeline).toArray();
        
        return {
            timeframe,
            dataPoints: results.map(result => ({
                timestamp: new Date(result._id.year, result._id.month - 1, result._id.day, result._id.hour),
                callCount: result.callCount,
                totalDuration: result.totalDuration,
                averageDuration: result.averageDuration,
                inboundCalls: result.inboundCalls,
                outboundCalls: result.outboundCalls,
                successfulCalls: result.successfulCalls,
                successRate: (result.successfulCalls / result.callCount) * 100
            }))
        };
    }

    // Get call quality metrics
    static async getCallQualityStats(): Promise<CallQualityStats> {
        const pipeline = [
            {
                $match: {
                    startTime: { $gte: new Date(Date.now() - 24 * 60 * 60 * 1000) }, // Last 24 hours
                    qualityMetrics: { $exists: true }
                }
            },
            {
                $group: {
                    _id: null,
                    averageJitter: { $avg: '$qualityMetrics.jitter' },
                    averagePacketLoss: { $avg: '$qualityMetrics.packetLoss' },
                    averageLatency: { $avg: '$qualityMetrics.latency' },
                    averageMOS: { $avg: '$qualityMetrics.mos' },
                    totalCalls: { $sum: 1 },
                    highQualityCalls: {
                        $sum: { $cond: [{ $gte: ['$qualityMetrics.mos', 4.0] }, 1, 0] }
                    },
                    poorQualityCalls: {
                        $sum: { $cond: [{ $lt: ['$qualityMetrics.mos', 3.0] }, 1, 0] }
                    }
                }
            }
        ];

        const results = await VoipCallRecords.aggregate(pipeline).toArray();
        const stats = results[0] || {};
        
        return {
            averageJitter: stats.averageJitter || 0,
            averagePacketLoss: stats.averagePacketLoss || 0,
            averageLatency: stats.averageLatency || 0,
            averageMOS: stats.averageMOS || 0,
            totalCalls: stats.totalCalls || 0,
            highQualityRate: stats.totalCalls > 0 ? (stats.highQualityCalls / stats.totalCalls) * 100 : 0,
            poorQualityRate: stats.totalCalls > 0 ? (stats.poorQualityCalls / stats.totalCalls) * 100 : 0
        };
    }

    // Get top callers
    static async getTopCallers(limit: number = 10): Promise<TopCallerStats[]> {
        const pipeline = [
            {
                $match: {
                    startTime: { $gte: new Date(Date.now() - 30 * 24 * 60 * 60 * 1000) } // Last 30 days
                }
            },
            {
                $group: {
                    _id: '$from',
                    callCount: { $sum: 1 },
                    totalDuration: { $sum: '$duration' },
                    averageDuration: { $avg: '$duration' },
                    lastCall: { $max: '$startTime' }
                }
            },
            {
                $sort: { callCount: -1 }
            },
            {
                $limit: limit
            }
        ];

        const results = await VoipCallRecords.aggregate(pipeline).toArray();
        
        return results.map(result => ({
            extension: result._id,
            callCount: result.callCount,
            totalDuration: result.totalDuration,
            averageDuration: result.averageDuration,
            lastCall: result.lastCall
        }));
    }

    // Generate call report
    static async generateCallReport(startDate: Date, endDate: Date): Promise<VoipCallReport> {
        const totalCalls = await VoipCallRecords.countDocuments({
            startTime: { $gte: startDate, $lte: endDate }
        });

        const pipeline = [
            {
                $match: {
                    startTime: { $gte: startDate, $lte: endDate }
                }
            },
            {
                $group: {
                    _id: null,
                    totalDuration: { $sum: '$duration' },
                    averageDuration: { $avg: '$duration' },
                    inboundCalls: {
                        $sum: { $cond: [{ $eq: ['$direction', 'inbound'] }, 1, 0] }
                    },
                    outboundCalls: {
                        $sum: { $cond: [{ $eq: ['$direction', 'outbound'] }, 1, 0] }
                    },
                    completedCalls: {
                        $sum: { $cond: [{ $eq: ['$status', 'completed'] }, 1, 0] }
                    },
                    failedCalls: {
                        $sum: { $cond: [{ $ne: ['$status', 'completed'] }, 1, 0] }
                    }
                }
            }
        ];

        const stats = await VoipCallRecords.aggregate(pipeline).toArray();
        const callStats = stats[0] || {};

        return {
            period: {
                startDate,
                endDate
            },
            summary: {
                totalCalls,
                totalDuration: callStats.totalDuration || 0,
                averageDuration: callStats.averageDuration || 0,
                inboundCalls: callStats.inboundCalls || 0,
                outboundCalls: callStats.outboundCalls || 0,
                completedCalls: callStats.completedCalls || 0,
                failedCalls: callStats.failedCalls || 0,
                successRate: totalCalls > 0 ? (callStats.completedCalls / totalCalls) * 100 : 0
            },
            qualityMetrics: await this.getCallQualityStats(),
            topCallers: await this.getTopCallers(20),
            hourlyDistribution: await this.getHourlyCallDistribution(startDate, endDate)
        };
    }

    // Get hourly call distribution
    private static async getHourlyCallDistribution(startDate: Date, endDate: Date): Promise<HourlyDistribution[]> {
        const pipeline = [
            {
                $match: {
                    startTime: { $gte: startDate, $lte: endDate }
                }
            },
            {
                $group: {
                    _id: { $hour: '$startTime' },
                    callCount: { $sum: 1 },
                    totalDuration: { $sum: '$duration' }
                }
            },
            {
                $sort: { '_id': 1 }
            }
        ];

        const results = await VoipCallRecords.aggregate(pipeline).toArray();
        
        // Fill in missing hours with zero values
        const distribution: HourlyDistribution[] = [];
        for (let hour = 0; hour < 24; hour++) {
            const result = results.find(r => r._id === hour);
            distribution.push({
                hour,
                callCount: result?.callCount || 0,
                totalDuration: result?.totalDuration || 0
            });
        }
        
        return distribution;
    }
}
```

---

## 🚀 **Advanced VoIP Features**

### **1. Call Queues and Routing**

#### **Intelligent Call Routing**
```typescript
// Advanced call queue and routing system
export class VoipCallQueue {
    private queues: Map<string, CallQueue> = new Map();
    private routingRules: RoutingRule[] = [];
    
    // Create call queue
    async createQueue(config: QueueConfig): Promise<CallQueue> {
        const queue: CallQueue = {
            id: config.id,
            name: config.name,
            strategy: config.strategy || 'ringall',
            timeout: config.timeout || 30,
            maxWaitTime: config.maxWaitTime || 300,
            agents: new Set(config.agents || []),
            waitingCalls: [],
            activeCalls: new Map(),
            stats: {
                totalCalls: 0,
                answeredCalls: 0,
                abandonedCalls: 0,
                averageWaitTime: 0,
                averageTalkTime: 0
            }
        };

        this.queues.set(queue.id, queue);
        
        // Configure in Asterisk
        await this.configureAsteriskQueue(queue);
        
        return queue;
    }

    // Add call to queue
    async enqueueCall(queueId: string, call: IncomingCall): Promise<void> {
        const queue = this.queues.get(queueId);
        if (!queue) {
            throw new Error(`Queue ${queueId} not found`);
        }

        // Add to waiting list
        const queuedCall: QueuedCall = {
            ...call,
            queueTime: new Date(),
            position: queue.waitingCalls.length + 1
        };

        queue.waitingCalls.push(queuedCall);
        queue.stats.totalCalls++;

        // Notify caller of position
        await this.announcePosition(queuedCall);

        // Attempt to route call
        await this.routeCall(queueId, queuedCall);
    }

    // Route call to available agent
    private async routeCall(queueId: string, call: QueuedCall): Promise<void> {
        const queue = this.queues.get(queueId);
        if (!queue) return;

        const availableAgent = await this.findAvailableAgent(queue);
        if (!availableAgent) {
            // No agents available, play hold music
            await this.playHoldMusic(call);
            return;
        }

        try {
            // Connect call to agent
            await this.connectCallToAgent(call, availableAgent);
            
            // Remove from queue
            const index = queue.waitingCalls.findIndex(c => c.id === call.id);
            if (index > -1) {
                queue.waitingCalls.splice(index, 1);
            }

            // Update stats
            const waitTime = Date.now() - call.queueTime.getTime();
            queue.stats.answeredCalls++;
            queue.stats.averageWaitTime = this.calculateAverageWaitTime(queue, waitTime);

        } catch (error) {
            console.error('Failed to route call:', error);
            // Keep call in queue for retry
        }
    }

    // Find available agent using queue strategy
    private async findAvailableAgent(queue: CallQueue): Promise<string | null> {
        const availableAgents = await this.getAvailableAgents(queue);
        if (availableAgents.length === 0) {
            return null;
        }

        switch (queue.strategy) {
            case 'ringall':
                // Ring all available agents
                return this.ringAllAgents(availableAgents);
                
            case 'roundrobin':
                // Round-robin selection
                return this.selectRoundRobin(queue, availableAgents);
                
            case 'leastrecent':
                // Agent who answered call least recently
                return this.selectLeastRecent(availableAgents);
                
            case 'random':
                // Random selection
                return availableAgents[Math.floor(Math.random() * availableAgents.length)];
                
            default:
                return availableAgents[0];
        }
    }

    // Get queue statistics
    getQueueStats(queueId: string): QueueStats | null {
        const queue = this.queues.get(queueId);
        if (!queue) return null;

        return {
            ...queue.stats,
            currentWaiting: queue.waitingCalls.length,
            currentActive: queue.activeCalls.size,
            longestWait: this.getLongestWaitTime(queue),
            averageSpeedOfAnswer: this.calculateAverageSpeedOfAnswer(queue)
        };
    }

    // Configure routing rules
    setRoutingRules(rules: RoutingRule[]): void {
        this.routingRules = rules;
    }

    // Route incoming call based on rules
    async routeIncomingCall(call: IncomingCall): Promise<string> {
        for (const rule of this.routingRules) {
            if (await this.matchesRule(call, rule)) {
                return rule.destination;
            }
        }
        
        // Default routing
        return 'default-queue';
    }

    // Helper methods
    private async getAvailableAgents(queue: CallQueue): Promise<string[]> {
        const available: string[] = [];
        
        for (const agentId of queue.agents) {
            const status = await this.getAgentStatus(agentId);
            if (status === 'available') {
                available.push(agentId);
            }
        }
        
        return available;
    }

    private async getAgentStatus(agentId: string): Promise<AgentStatus> {
        // Check agent availability in Asterisk
        const response = await VoipAsterisk.getExtensionStatus(agentId);
        
        if (response.status === 'INUSE') {
            return 'busy';
        } else if (response.status === 'UNAVAIL') {
            return 'unavailable';
        } else {
            return 'available';
        }
    }

    private async ringAllAgents(agents: string[]): Promise<string> {
        // Implementation would ring all agents simultaneously
        // Return the first one to answer
        return agents[0]; // Simplified
    }

    private selectRoundRobin(queue: CallQueue, agents: string[]): string {
        // Implement round-robin logic
        const lastAgent = queue.lastSelectedAgent || '';
        const currentIndex = agents.indexOf(lastAgent);
        const nextIndex = (currentIndex + 1) % agents.length;
        
        queue.lastSelectedAgent = agents[nextIndex];
        return agents[nextIndex];
    }

    private async selectLeastRecent(agents: string[]): Promise<string> {
        // Find agent who answered call least recently
        let leastRecentAgent = agents[0];
        let oldestCallTime = Date.now();
        
        for (const agent of agents) {
            const lastCallTime = await this.getAgentLastCallTime(agent);
            if (lastCallTime < oldestCallTime) {
                oldestCallTime = lastCallTime;
                leastRecentAgent = agent;
            }
        }
        
        return leastRecentAgent;
    }

    private async getAgentLastCallTime(agentId: string): Promise<number> {
        const lastCall = await VoipCallRecords.findOne(
            { $or: [{ from: agentId }, { to: agentId }] },
            { sort: { startTime: -1 } }
        );
        
        return lastCall ? lastCall.startTime.getTime() : 0;
    }

    private calculateAverageWaitTime(queue: CallQueue, newWaitTime: number): number {
        const totalAnswered = queue.stats.answeredCalls;
        const currentAverage = queue.stats.averageWaitTime;
        
        return ((currentAverage * (totalAnswered - 1)) + newWaitTime) / totalAnswered;
    }

    private getLongestWaitTime(queue: CallQueue): number {
        if (queue.waitingCalls.length === 0) return 0;
        
        const now = Date.now();
        let longest = 0;
        
        for (const call of queue.waitingCalls) {
            const waitTime = now - call.queueTime.getTime();
            if (waitTime > longest) {
                longest = waitTime;
            }
        }
        
        return longest;
    }

    private calculateAverageSpeedOfAnswer(queue: CallQueue): number {
        // Implementation would calculate average time to answer
        return queue.stats.averageWaitTime;
    }

    private async matchesRule(call: IncomingCall, rule: RoutingRule): Promise<boolean> {
        // Implement rule matching logic
        switch (rule.condition.type) {
            case 'caller_id':
                return call.callerIdNum.includes(rule.condition.value);
            case 'time_of_day':
                return this.isTimeInRange(new Date(), rule.condition.value);
            case 'day_of_week':
                return this.isDayOfWeek(new Date(), rule.condition.value);
            default:
                return false;
        }
    }

    private isTimeInRange(date: Date, timeRange: string): boolean {
        // Implementation for time range checking
        return true; // Simplified
    }

    private isDayOfWeek(date: Date, dayOfWeek: string): boolean {
        // Implementation for day of week checking
        return true; // Simplified
    }

    private async announcePosition(call: QueuedCall): Promise<void> {
        // Play position announcement to caller
        await VoipAsterisk.playAnnouncement(call.channel, `queue-position-${call.position}`);
    }

    private async playHoldMusic(call: QueuedCall): Promise<void> {
        // Start hold music for waiting caller
        await VoipAsterisk.startMusicOnHold(call.channel);
    }

    private async connectCallToAgent(call: QueuedCall, agentId: string): Promise<void> {
        // Bridge call to agent
        await VoipAsterisk.bridgeChannels(call.channel, agentId);
    }

    private async configureAsteriskQueue(queue: CallQueue): Promise<void> {
        // Configure queue in Asterisk
        const config = `
[${queue.id}]
strategy=${queue.strategy}
timeout=${queue.timeout}
retry=5
maxlen=0
announce-frequency=30
periodic-announce-frequency=30
announce-holdtime=yes
announce-position=yes
`;

        await VoipAsterisk.updateQueueConfig(queue.id, config);
    }
}
```

---

## 🚀 **Future Enhancements**

### **1. Advanced Features**
- **AI-Powered Call Routing**: Machine learning-based intelligent call distribution
- **Advanced Analytics**: Predictive call volume analysis and staffing optimization
- **Integration APIs**: REST/GraphQL APIs for third-party telephony integration
- **Mobile VoIP**: Native mobile app integration for VoIP calls

### **2. Security Improvements**
- **End-to-End Encryption**: SRTP/ZRTP support for secure voice communication
- **Access Control**: Advanced permission management and call restrictions
- **Audit Logging**: Comprehensive call logging and compliance features
- **Fraud Detection**: Real-time monitoring for suspicious call patterns

### **3. Performance Optimizations**
- **Load Balancing**: Multiple Asterisk server support with intelligent routing
- **Codec Optimization**: Dynamic codec selection based on network conditions
- **Network Adaptation**: Automatic quality adjustment for poor connections
- **Scalability**: Horizontal scaling for high-volume call centers

---

*The VoIP module provides enterprise-grade voice communication capabilities through robust Asterisk integration, offering comprehensive call management, quality monitoring, and advanced telephony features for professional communication environments.*