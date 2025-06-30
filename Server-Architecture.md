## Server-Side Architecture

This document provides detailed technical information about the server-side OAuth implementation in the MIND Diet Tracker PWA.

## Overview

The MIND Diet Tracker now includes a server-side component that handles OAuth authentication flows for cloud synchronization. This architecture provides enhanced security, reliability, and maintainability compared to client-side OAuth implementations.

## Architecture Benefits

### Security Improvements

- **Server-side Token Exchange**: OAuth client secrets are never exposed to the client
- **Secure Token Storage**: Tokens are handled server-side during the exchange process
- **Reduced Attack Surface**: Client-side code doesn't need to handle sensitive OAuth operations

### Reliability Enhancements

- **Centralized Error Handling**: Consistent error handling across all OAuth providers
- **Token Refresh Management**: Server handles token refresh with proper error recovery
- **Logging and Monitoring**: Comprehensive server-side logging for debugging

### Maintainability

- **Provider Agnostic**: Easy to add new cloud providers
- **Consistent API**: Standardized OAuth flow across providers
- **Environment Configuration**: Centralized configuration management

## Server Implementation

### Technology Stack

- **Runtime**: Node.js (version 18 or higher)
- **Framework**: Express.js
- **HTTP Client**: Axios for OAuth token exchanges
- **Logging**: Custom logger with configurable levels
- **CORS**: Cross-origin resource sharing for client communication

### File Structure

```
server/
├── server.js          # Main Express server with OAuth endpoints
├── logger.js          # Server-side logging implementation
└── package.json       # Server dependencies
```

### Dependencies

```json
{
  "express": "^4.19.2",
  "axios": "^1.7.2",
  "cors": "^2.8.5"
}
```

## OAuth Endpoints

### Google Drive OAuth

#### Authentication Initiation
```
GET /api/gdrive/auth?state={state}
```

**Parameters:**
- `state` (optional): Random string for CSRF protection

**Response:** Redirects to Google OAuth authorization page

**Functionality:**
The endpoint constructs the Google OAuth authorization URL with proper parameters including client ID, redirect URI, scopes, and access type. It supports state parameter passing for CSRF protection.

#### OAuth Callback
```
GET /api/gdrive/callback?code={code}&state={state}
```

**Parameters:**
- `code`: Authorization code from Google
- `state` (optional): State parameter for CSRF protection

**Response:** Redirects to client with tokens in URL parameters

**Functionality:**
The server exchanges the authorization code for access and refresh tokens using Google's token endpoint. It then redirects back to the client with the tokens embedded in URL parameters for secure transfer.

#### Token Refresh
```
POST /api/gdrive/refresh
Content-Type: application/json

{
  "refresh_token": "refresh_token_here"
}
```

**Response:**
```json
{
  "access_token": "new_access_token",
  "expires_in": 3600
}
```

**Functionality:**
The server uses the provided refresh token to obtain a new access token from Google's token endpoint. This handles token expiration automatically without requiring user re-authentication.

### Dropbox OAuth

#### Authentication Initiation
```
GET /api/dropbox/auth?state={state}
```

**Parameters:**
- `state` (optional): Random string for CSRF protection

**Response:** Redirects to Dropbox OAuth authorization page

**Functionality:**
Similar to Google Drive, this endpoint constructs the Dropbox OAuth authorization URL with appropriate parameters for app folder access and offline token requests.

#### OAuth Callback
```
GET /api/dropbox/callback?code={code}&state={state}
```

**Parameters:**
- `code`: Authorization code from Dropbox
- `state` (optional): State parameter for CSRF protection

**Response:** Redirects to client with tokens in URL parameters

**Functionality:**
The server exchanges the Dropbox authorization code for access and refresh tokens, then redirects to the client with the tokens. Dropbox uses form-encoded requests for token exchange.

#### Token Refresh
```
POST /api/dropbox/refresh
Content-Type: application/json

{
  "refresh_token": "refresh_token_here"
}
```

**Response:**
```json
{
  "access_token": "new_access_token",
  "expires_in": 14400
}
```

**Functionality:**
Handles Dropbox token refresh using the same pattern as Google Drive, with appropriate error handling and response formatting.

## Security Features

### Sensitive Data Masking

The server implements comprehensive sensitive data masking in logs to prevent exposure of OAuth tokens, authorization codes, and client secrets. All sensitive data is automatically detected and masked in log output.

### CORS Configuration

The server is configured to allow cross-origin requests from the client application, enabling the PWA to communicate with the OAuth server.

### Request Logging

All requests are logged with sensitive data protection, including user agent, IP address, and masked query parameters for debugging while maintaining security.

## Error Handling

### OAuth Error Responses

The server provides user-friendly error handling with appropriate HTTP status codes and redirects back to the client with error information when OAuth flows fail.

### Token Refresh Error Handling

When token refresh fails, the server returns appropriate HTTP status codes (400 for missing tokens, 401 for failed refresh) and logs detailed error information for debugging.

## Environment Configuration

### Required Variables

```bash
# Base URL for OAuth redirects (must be HTTPS in production)
APP_BASE_URL=https://yourdomain.com

# Google OAuth credentials
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

# Dropbox OAuth credentials
DROPBOX_CLIENT_ID=your_dropbox_app_key
DROPBOX_CLIENT_SECRET=your_dropbox_app_secret
```

### Optional Variables

```bash
# Server port (default: 3000)
PORT=3000

# Environment (default: development)
NODE_ENV=production

# Development mode (default: false)
VITE_DEV_MODE=false
```

### Redirect URI Configuration

The server constructs redirect URIs based on the `APP_BASE_URL` environment variable, ensuring consistent callback URLs for OAuth providers.

## Logging

### Log Levels

The server supports configurable log levels (ERROR, WARN, INFO, DEBUG) with automatic level selection based on development mode.

### Log Configuration

Logging is configured with timestamp display, color coding for development environments, and automatic sensitive data masking.

### Log Examples

**Server Startup:**
```
[INFO] Server starting with log level: INFO
[INFO] --- Server Environment Variables ---
[DEBUG] DROPBOX_CLIENT_ID: ***SET***
[DEBUG] GOOGLE_CLIENT_ID: ***SET***
[INFO] --- End Server Environment ---
[INFO] MIND PWA OAuth server listening on port 3000
```

**OAuth Flow:**
```
[INFO] Google Drive auth initiated { state: "present" }
[DEBUG] Redirecting to Google OAuth URL
[INFO] Google Drive OAuth callback received { code: "4/0AfJohXk...", state: "abc123" }
[DEBUG] Exchanging Google Drive authorization code for tokens...
[INFO] Google Drive token exchange successful { access_token: "ya29.a0AfJohXk...", refresh_token: "1//04dXk..." }
[DEBUG] Redirecting to PWA with Google Drive tokens
```

## Deployment

### Docker Deployment

The server is designed to work with Docker Compose, with automatic dependency installation and environment variable loading from the project root `.env` file.

### Traditional Deployment

For traditional deployment, the server can be started directly with Node.js after installing dependencies and configuring environment variables.

### Production Considerations

1. **HTTPS Required**: OAuth providers require HTTPS in production
2. **Environment Variables**: Ensure all required variables are set
3. **Logging**: Configure appropriate log levels for production
4. **Monitoring**: Set up monitoring for server health and OAuth errors
5. **Rate Limiting**: Consider implementing rate limiting for OAuth endpoints

## Client Integration

### Authentication Flow

The client integrates with the server through a standardized OAuth flow:

1. **Initiate Auth**: Client redirects to server OAuth endpoint
2. **Provider Auth**: Server redirects to cloud provider
3. **Callback**: Provider redirects back to server
4. **Token Exchange**: Server exchanges code for tokens
5. **Return**: Server redirects to client with tokens
6. **Storage**: Client stores tokens locally

### Token Management

The client handles token management through localStorage storage and automatic refresh via server endpoints when tokens expire.

### Error Handling

The client handles various error scenarios including missing tokens, expired tokens, network errors, and server errors with appropriate user feedback and recovery mechanisms. 