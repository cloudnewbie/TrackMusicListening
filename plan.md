# Music Listening Tracker - Development Plan

## Project Overview
A web application to track music listening habits and provide statistics on top artists and songs, integrated with Spotify and Google OAuth.

## Tech Stack
- **Frontend**: Next.js 14, React 18, Tailwind CSS v4, shadcn/ui, ESLint 9
- **Backend**: Postgres, Drizzle ORM
- **Infrastructure**: GitHub, Vercel, Sentry
- **Authentication**: Google OAuth
- **Music API**: Spotify Web API

## Development Phases

### Phase 1: Project Setup & Foundation ✅
- [x] Initialize Next.js project with TypeScript
- [x] Set up Tailwind CSS v4
- [x] Configure ESLint 9
- [x] Set up shadcn/ui components
- [x] Initialize Git repository
- [x] Create basic project structure
- [x] Set up pnpm workspace

### Phase 2: Database & Backend Foundation
- [ ] Set up PostgreSQL database
- [ ] Install and configure Drizzle ORM
- [ ] Design database schema for:
  - Users (Google OAuth integration)
  - Spotify connections
  - Listening history
  - Artists and songs
- [ ] Create database migrations
- [ ] Set up environment configuration

### Phase 3: Authentication System
- [ ] Set up Google OAuth integration
- [ ] Create user management system
- [ ] Implement session handling
- [ ] Add protected routes
- [ ] Create user profile management

### Phase 4: Spotify Integration
- [ ] Set up Spotify Developer account
- [ ] Implement Spotify OAuth flow
- [ ] Create Spotify API service layer
- [ ] Build data fetching for:
  - Recently played tracks
  - Top artists
  - Top tracks
  - Current listening status
- [ ] Implement data synchronization

### Phase 5: Core Application Features
- [ ] Create dashboard layout
- [ ] Build listening history view
- [ ] Implement statistics and analytics
- [ ] Create top artists/songs displays
- [ ] Add data visualization components
- [ ] Implement real-time updates

### Phase 6: User Interface & Experience
- [ ] Design and implement main dashboard
- [ ] Create responsive layouts
- [ ] Implement dark/light mode
- [ ] Add loading states and error handling
- [ ] Create mobile-friendly interface
- [ ] Implement smooth animations

### Phase 7: Testing & Quality Assurance
- [ ] Set up testing framework (Jest/Vitest)
- [ ] Write unit tests for business logic
- [ ] Create integration tests
- [ ] Implement end-to-end tests for core user journeys
- [ ] Set up testing CI/CD pipeline

### Phase 8: Deployment & Infrastructure
- [ ] Set up Vercel deployment
- [ ] Configure Sentry for error tracking
- [ ] Set up production database
- [ ] Implement environment management
- [ ] Set up monitoring and logging

### Phase 9: Performance & Polish
- [ ] Implement caching strategies
- [ ] Optimize database queries
- [ ] Add performance monitoring
- [ ] Implement progressive web app features
- [ ] Add offline capabilities

### Phase 10: Launch Preparation
- [ ] Final testing and bug fixes
- [ ] Performance optimization
- [ ] Security audit
- [ ] Documentation
- [ ] User onboarding flow

## Database Schema Design

### Tables
1. **users**
   - id (UUID, primary key)
   - google_id (string, unique)
   - email (string)
   - name (string)
   - avatar_url (string)
   - created_at (timestamp)
   - updated_at (timestamp)

2. **spotify_connections**
   - id (UUID, primary key)
   - user_id (UUID, foreign key)
   - spotify_user_id (string)
   - access_token (string, encrypted)
   - refresh_token (string, encrypted)
   - expires_at (timestamp)
   - created_at (timestamp)
   - updated_at (timestamp)

3. **listening_sessions**
   - id (UUID, primary key)
   - user_id (UUID, foreign key)
   - track_id (string)
   - artist_id (string)
   - album_id (string)
   - played_at (timestamp)
   - duration_ms (integer)
   - created_at (timestamp)

4. **tracks**
   - id (string, Spotify track ID)
   - name (string)
   - artist_id (string)
   - album_id (string)
   - duration_ms (integer)
   - popularity (integer)
   - created_at (timestamp)

5. **artists**
   - id (string, Spotify artist ID)
   - name (string)
   - genres (string[])
   - popularity (integer)
   - created_at (timestamp)

6. **albums**
   - id (string, Spotify album ID)
   - name (string)
   - artist_id (string)
   - release_date (date)
   - album_type (string)
   - created_at (timestamp)

## Open Questions Requiring Input

1. **Data Retention**: How long should we keep listening history data? Should we implement data archiving or deletion policies?

2. **Real-time Updates**: Do you want real-time updates when users are actively listening, or is periodic sync (e.g., every 15 minutes) sufficient?

3. **Privacy Settings**: What level of privacy controls do users need? Should they be able to make their listening history private/public?

4. **Data Export**: Should users be able to export their listening data (CSV, JSON)?

5. **Social Features**: Do you want any social features like sharing top artists/songs or comparing with friends?

6. **Analytics Depth**: What specific statistics are most important? (e.g., listening time by day/week, genre breakdown, mood analysis)

7. **Mobile App**: Is a mobile app in scope, or should we focus on responsive web design?

8. **Premium Features**: Any premium/paid features planned for future iterations?

## Success Metrics

- [ ] User authentication success rate > 95%
- [ ] Spotify data sync success rate > 90%
- [ ] Page load time < 2 seconds
- [ ] Test coverage > 80%
- [ ] Zero critical security vulnerabilities
- [ ] Successful deployment to Vercel
- [ ] Error tracking via Sentry

## Risk Mitigation

- **Spotify API Limits**: Implement rate limiting and caching
- **OAuth Security**: Use secure session management and token encryption
- **Data Privacy**: Implement proper data encryption and access controls
- **Performance**: Monitor database query performance and implement indexing
- **Scalability**: Design database schema for future growth

## Next Steps

1. Start with Phase 1: Project Setup & Foundation
2. Set up development environment
3. Create initial project structure
4. Begin database schema design
5. Set up authentication flow

---

*This plan will be updated as we progress through each phase. Check off completed items and add new requirements as they emerge.*