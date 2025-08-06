# Fitness Tracker Smart Contract

A Stacks blockchain smart contract that helps users build and track their exercise routines while earning NFT fitness medals for achieving milestones.

## Overview

The Fitness Tracker smart contract enables users to create personalized exercise routines, track their completion progress, and earn collectible NFT medals as they hit fitness milestones. It's designed to gamify fitness habits and provide on-chain proof of workout achievements.

## Key Features

### 🏋️ Routine Management
- **Create Routines**: Users can create custom exercise routines with detailed descriptions
- **Complete Routines**: Mark routines as completed to track progress
- **Modify Routines**: Update routine details before completion
- **Cancel Routines**: Remove unwanted routines from your tracker

### 🏅 Achievement System
- **NFT Medals**: Earn unique fitness medals as collectible NFTs
- **Progressive Milestones**: Four achievement levels to unlock
- **On-chain Verification**: All achievements are permanently recorded

### 📊 Progress Tracking
- **Total Routines**: Track all routines you've ever created
- **Completed Routines**: See how many workouts you've finished
- **Active Routines**: Monitor your current ongoing routines

## Achievement Milestones

| Medal | Requirement | Description |
|-------|-------------|-------------|
| 🥉 **Starter** | Complete 1 routine | Your first fitness achievement |
| 🥈 **Dedicated-10** | Complete 10 routines | Showing real commitment |
| 🥇 **Champion-50** | Complete 50 routines | You're a fitness champion |
| 🏆 **Fitness Legend** | Complete 100 routines | Ultimate fitness dedication |

## Public Functions

### `create-routine`
```clarity
(create-routine (routine-name (string-utf8 256)) (exercise-details (string-utf8 1024)))
```
Creates a new exercise routine. Returns the unique routine ID.

**Parameters:**
- `routine-name`: Name of your routine (max 256 characters)
- `exercise-details`: Detailed description of exercises (max 1024 characters)

### `complete-routine`
```clarity
(complete-routine (routine-id uint))
```
Marks a routine as completed and evaluates fitness milestones for medal awards.

### `cancel-routine`
```clarity
(cancel-routine (routine-id uint))
```
Removes a routine from your tracker entirely.

### `modify-routine`
```clarity
(modify-routine (routine-id uint) (routine-name (string-utf8 256)) (exercise-details (string-utf8 1024)))
```
Updates routine details. Only works for incomplete routines.

## Read-Only Functions

### `check-routine`
```clarity
(check-routine (routine-id uint) (member principal))
```
Returns detailed information about a specific routine.

### `view-progress`
```clarity
(view-progress (member principal))
```
Returns a member's complete fitness progress statistics.

### `has-fitness-medal`
```clarity
(has-fitness-medal (member principal) (medal-name (string-ascii 50)))
```
Checks if a member has earned a specific fitness medal.

### `routine-exists`
```clarity
(routine-exists (routine-id uint) (member principal))
```
Verifies if a routine exists for a given member.

## Error Codes

- `u100`: Not authorized (only trainer functions)
- `u101`: Routine not found
- `u102`: Routine already completed
- `u103`: Not a member (unused in current implementation)
- `u104`: Invalid routine (empty name or exceeds character limits)

## Usage Example

```clarity
;; Create a new workout routine
(contract-call? .fitness-tracker create-routine 
    u"Morning Cardio" 
    u"30 min run + 15 min stretching")

;; Complete the routine (assuming routine-id is 0)
(contract-call? .fitness-tracker complete-routine u0)

;; Check your progress
(contract-call? .fitness-tracker view-progress tx-sender)

;; See if you earned the starter medal
(contract-call? .fitness-tracker has-fitness-medal tx-sender "starter")
```

## Technical Details

- **Language**: Clarity (Stacks blockchain)
- **NFT Standard**: Uses `define-non-fungible-token` for medals
- **Storage**: On-chain storage for all routine and progress data
- **Gas Optimization**: Efficient data structures and minimal storage operations

## Development

This contract is ready for deployment on the Stacks blockchain. All functions include proper error handling and input validation to ensure secure operation.
