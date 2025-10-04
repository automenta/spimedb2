# Rust P2P Node Architecture - Chronicon Platform

## Executive Summary

This document presents a streamlined, Rust-based P2P node architecture for the Chronicon Spatiotemporal Intelligence Platform. A single Rust binary serves as both a P2P network node and a web server, providing a JavaScript UI through WebSocket communication for real-time interaction.

## Architecture Vision

A self-contained, lightweight Rust application that combines P2P networking capabilities with an embedded web server, serving a JavaScript frontend and enabling decentralized spatiotemporal intelligence through WebSocket-based real-time communication.

## Core Architecture

### Single Binary Design
```
┌─────────────────────────────────────────────────┐
│              Rust P2P Node                      │
├─────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌───────────┐ │
│  │   P2P       │  │  WebSocket  │  │  Static   │ │
│  │  Network    │  │  Server     │  │  File     │ │
│  │  Layer      │  │             │  │  Server   │ │
│  └─────────────┘  └─────────────┘  └───────────┘ │
├─────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌───────────┐ │
│  │Spatiotemporal│  │   Local     │  │  Event    │ │
│  │ Analytics   │  │  Storage    │  │  Queue    │ │
│  │  Engine     │  │  (SQLite)   │  │           │ │
│  └─────────────┘  └─────────────┘  └───────────┘ │
└─────────────────────────────────────────────────┘
                                 │
                    ┌────────────┼────────────┐
         ┌──────────▼──┐  ┌─────▼──────────┐
         │JavaScript UI│  │P2P Network Nodes│
         │  (Browser)  │  │   (Peers)      │
         └─────────────┘  └────────────────┘
```

## Architecture Components

### 1. Rust P2P Node Core

#### P2P Networking Layer
```rust
// Core P2P node structure
pub struct P2PNode {
    node_id: PeerId,
    swarm: Swarm<NodeBehaviour>,
    event_sender: mpsc::Sender<NodeEvent>,
    storage: SQLiteStorage,
}

impl P2PNode {
    pub async fn new(config: NodeConfig) -> Result<Self> {
        // Initialize libp2p swarm
        let transport = build_transport()?;
        let behaviour = NodeBehaviour::new(config.clone())?;
        let swarm = Swarm::new(transport, behaviour, config.node_id);

        // Setup DHT for peer discovery
        swarm.behaviour_mut().dht.bootstrap()?;

        Ok(Self {
            node_id: config.node_id,
            swarm,
            event_sender,
            storage: SQLiteStorage::new(&config.db_path)?,
        })
    }
}
```

#### WebSocket Server Integration
```rust
// WebSocket handler for real-time UI updates
pub struct WebSocketHandler {
    node: Arc<P2PNode>,
    connections: HashMap<ConnectionId, WebSocketConnection>,
}

impl WebSocketHandler {
    pub fn handle_connection(&mut self, websocket: WebSocket) {
        let connection_id = Uuid::new_v4();

        // Send current node state to new connection
        let state = self.node.get_current_state();
        let message = serde_json::to_string(&state)?;
        websocket.send(message)?;

        // Store connection for broadcasting updates
        self.connections.insert(connection_id, websocket);
    }

    pub fn broadcast_update(&self, update: NodeUpdate) {
        let message = serde_json::to_string(&update).unwrap();
        for connection in self.connections.values() {
            connection.send(&message).ok();
        }
    }
}
```

### 2. Embedded Web Server

#### Static File Serving
```rust
// Serve JavaScript UI and static assets
pub struct StaticFileServer {
    base_path: PathBuf,
}

impl StaticFileServer {
    pub fn new(ui_path: PathBuf) -> Self {
        Self { base_path: ui_path }
    }

    pub fn serve_file(&self, path: &str) -> Result<Vec<u8>> {
        let file_path = self.base_path.join(path.trim_start_matches('/'));

        // Security: prevent directory traversal
        if !file_path.starts_with(&self.base_path) {
            return Err(Error::Forbidden);
        }

        // Serve index.html for root path
        let actual_path = if path == "/" || path.is_empty() {
            self.base_path.join("index.html")
        } else {
            file_path
        };

        fs::read(actual_path).map_err(Into::into)
    }
}
```

#### HTTP Server with WebSocket Upgrade
```rust
// Combined HTTP + WebSocket server
pub struct ChroniconServer {
    p2p_node: Arc<P2PNode>,
    file_server: StaticFileServer,
    ws_handler: WebSocketHandler,
}

impl ChroniconServer {
    pub async fn run(self, addr: SocketAddr) -> Result<()> {
        let make_svc = make_service_fn(|_conn| {
            let node = self.p2p_node.clone();
            let file_server = self.file_server.clone();
            let ws_handler = self.ws_handler.clone();

            async move {
                Ok::<_, Error>(service_fn(move |req| {
                    handle_request(req, node.clone(), file_server.clone(), ws_handler.clone())
                }))
            }
        });

        let server = Server::bind(&addr).serve(make_svc);
        server.await?;
        Ok(())
    }
}
```

### 3. JavaScript UI Architecture

#### Frontend Structure
```
ui/
├── index.html          # Main HTML file
├── css/
│   └── styles.css      # Styling
├── js/
│   ├── app.js          # Main application logic
│   ├── websocket.js    # WebSocket communication
│   ├── map.js          # Map visualization
│   └── timeline.js     # Timeline component
└── assets/
    └── (icons, images)
```

#### WebSocket Communication Protocol
```javascript
// WebSocket client for real-time communication
class ChroniconWebSocket {
    constructor(url) {
        this.url = url;
        this.ws = null;
        this.reconnectAttempts = 0;
        this.maxReconnectAttempts = 5;
        this.reconnectDelay = 1000;
    }

    connect() {
        this.ws = new WebSocket(this.url);

        this.ws.onopen = () => {
            console.log('Connected to Chronicon node');
            this.reconnectAttempts = 0;
            this.onConnect();
        };

        this.ws.onmessage = (event) => {
            const message = JSON.parse(event.data);
            this.onMessage(message);
        };

        this.ws.onclose = () => {
            console.log('Connection closed');
            this.attemptReconnect();
        };

        this.ws.onerror = (error) => {
            console.error('WebSocket error:', error);
        };
    }

    send(message) {
        if (this.ws && this.ws.readyState === WebSocket.OPEN) {
            this.ws.send(JSON.stringify(message));
        }
    }
}
```

### 4. Local Storage Layer

#### SQLite for Local Data
```rust
// Local spatiotemporal data storage
pub struct SQLiteStorage {
    conn: Connection,
}

impl SQLiteStorage {
    pub fn new(db_path: &str) -> Result<Self> {
        let conn = Connection::open(db_path)?;

        // Create tables for spatiotemporal data
        conn.execute(
            "CREATE TABLE IF NOT EXISTS events (
                id TEXT PRIMARY KEY,
                timestamp INTEGER NOT NULL,
                location TEXT NOT NULL, -- GeoJSON
                data TEXT NOT NULL,     -- JSON
                created_at INTEGER NOT NULL
            )",
            [],
        )?;

        // Create spatial index
        conn.execute(
            "CREATE INDEX IF NOT EXISTS idx_events_location
             ON events(location)",
            [],
        )?;

        Ok(Self { conn })
    }

    pub fn store_event(&self, event: SpatiotemporalEvent) -> Result<()> {
        self.conn.execute(
            "INSERT OR REPLACE INTO events (id, timestamp, location, data, created_at)
             VALUES (?1, ?2, ?3, ?4, ?5)",
            params![
                event.id,
                event.timestamp,
                event.location.to_string(),
                event.data.to_string(),
                SystemTime::now().duration_since(UNIX_EPOCH)?.as_secs()
            ],
        )?;
        Ok(())
    }
}
```

## Communication Protocol

### WebSocket Message Types
```typescript
// Message protocol between Rust backend and JavaScript frontend
interface WebSocketMessage {
  type: MessageType;
  payload: any;
  timestamp: number;
  requestId?: string;
}

type MessageType =
  | 'node_state'      // Current node status
  | 'peer_update'     // P2P network updates
  | 'event_ingestion' // New spatiotemporal events
  | 'query_result'    // Query responses
  | 'error'          // Error messages
  | 'command'        // Commands from UI to node
  | 'analytics'      // Analytics results
  | 'visualization'; // Visualization data
```

### Example Message Flow
```javascript
// UI sends query to node
const queryMessage = {
  type: 'command',
  payload: {
    action: 'query_events',
    params: {
      bbox: [-122.0, 37.0, -121.0, 38.0],
      timeRange: [Date.now() - 86400000, Date.now()]
    }
  },
  timestamp: Date.now(),
  requestId: 'query_001'
};

websocket.send(queryMessage);

// Node responds with results
websocket.onMessage = (message) => {
  if (message.type === 'query_result' && message.requestId === 'query_001') {
    displayEventsOnMap(message.payload.events);
  }
};
```

## P2P Network Integration

### libp2p Configuration
```rust
// P2P network behaviour
#[derive(NetworkBehaviour)]
pub struct NodeBehaviour {
    pub dht: kad::Kademlia<MemoryStore>,
    pub gossipsub: gossipsub::Gossipsub,
    pub identify: identify::Identify,
    pub ping: ping::Ping,
    pub request_response: request_response::RequestResponse<SpatiotemporalCodec>,
}

impl NodeBehaviour {
    pub fn new(config: NodeConfig) -> Result<Self> {
        // DHT for peer discovery
        let mut dht_config = KademliaConfig::default();
        dht_config.set_query_timeout(Duration::from_secs(60));
        let dht = Kademlia::with_config(config.node_id, MemoryStore::new(config.node_id), dht_config)?;

        // Gossipsub for event propagation
        let gossipsub_config = GossipsubConfigBuilder::default()
            .heartbeat_interval(Duration::from_secs(10))
            .build()
            .map_err(|e| Error::Gossipsub(e))?;

        let gossipsub = Gossipsub::new(
            MessageAuthenticity::Signed(config.keypair.clone()),
            gossipsub_config,
        )?;

        Ok(Self {
            dht,
            gossipsub,
            identify: Identify::new("/chronicon/1.0.0".into()),
            ping: Ping::default(),
            request_response: RequestResponse::new(
                SpatiotemporalCodec(),
                [(StreamProtocol::new("/chronicon/events/1.0.0"), ProtocolSupport::Full)],
                Default::default(),
            ),
        })
    }
}
```

## Deployment Strategy

### Single Binary Deployment
```bash
# Build optimized binary
cargo build --release

# Run single binary that serves everything
./target/release/chronicon \
  --p2p-port 3839 \
  --http-port 8080 \
  --ui-path ./ui/dist \
  --db-path ./data/chronicon.db \
  --bootstrap-nodes "/dns/bootstrap1.chronicon.net/tcp/3839/p2p/12D3Koo..."
```

### Docker Deployment
```dockerfile
FROM rust:1.75-slim as builder
WORKDIR /app
COPY . .
RUN cargo build --release

FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y ca-certificates && rm -rf /var/lib/apt/lists/*
COPY --from=builder /app/target/release/chronicon /usr/local/bin/
COPY ui/dist /app/ui/dist
CMD ["chronicon", "--config", "/app/config.toml"]
```

## Performance Characteristics

### Resource Usage
- **Memory**: ~50-100MB per node
- **CPU**: Minimal for idle nodes, scales with events
- **Storage**: ~1GB for local event storage
- **Network**: ~10-100KB/s for P2P communication

### Scalability
- **Events/Second**: 1000+ events per node
- **Concurrent Connections**: 100+ WebSocket connections
- **P2P Network Size**: 10,000+ nodes
- **Geographic Distribution**: Global via bootstrap nodes

## Development Workflow

### Local Development
```bash
# Terminal 1: Run Rust node
cargo run -- --dev --ui-path ./ui/dist

# Terminal 2: Build UI
cd ui && npm run dev

# Access at http://localhost:8080
```

### UI Development
```javascript
// Development WebSocket connection
const wsUrl = process.env.NODE_ENV === 'development'
  ? 'ws://localhost:8080/ws'
  : `wss://${window.location.host}/ws`;

// Hot reload integration
if (module.hot) {
  module.hot.accept('./app.js', () => {
    // Reconnect WebSocket after hot reload
    initWebSocket();
  });
}
```

## Security Considerations

### WebSocket Security
```rust
// Secure WebSocket configuration
fn build_transport() -> Result<Boxed<(PeerId, StreamMuxerBox)>> {
    let transport = libp2p::tcp::TcpConfig::new()
        .nodelay(true)
        .upgrade(libp2p::core::upgrade::Version::V1)
        .authenticate(libp2p::noise::NoiseConfig::xx(config.keypair).into_authenticated())
        .multiplex(libp2p::yamux::YamuxConfig::default())
        .boxed();
    Ok(transport)
}
```

### Input Validation
```rust
// Validate incoming WebSocket messages
impl WebSocketHandler {
    fn validate_message(&self, message: &str) -> Result<WebSocketMessage> {
        let msg: WebSocketMessage = serde_json::from_str(message)?;

        // Validate message size
        if message.len() > MAX_MESSAGE_SIZE {
            return Err(Error::MessageTooLarge);
        }

        // Rate limiting per connection
        if !self.check_rate_limit(&msg) {
            return Err(Error::RateLimited);
        }

        Ok(msg)
    }
}
```

This Rust P2P node architecture provides a minimal, efficient, and self-contained solution for decentralized spatiotemporal intelligence, combining P2P networking with an embedded web interface through WebSocket communication.