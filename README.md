# Picard Scripting Examples

This repository contains examples and template samples of Picard Scripting for various use cases.

The scripts are designed to help users automate tasks and streamline workflows using Picard's scripting capabilities.

## Usage
It’s scripting functionality is a little daunting to start with but is incredibly powerful. You can create scripts which run either when you drop in an album to tag or to run manually.

You can create and edit scripts under OPTIONS > Scripting

If you tick the box next to the script the script will run automatically.

If you do not tick the box you select the files you want to run the script on, right click and go to RUN SCRIPTS > (name)

## Serento Community
This is referenced directly  from the Serento community, and the scripts are focussed on optimising your music library for
Serento, although they can be used for other purposes as well.

**Serento:** https://app.serento.com

**MusicBrainz Picard:** https://picard.musicbrainz.org

**Serento Community:** https://community.serento.app

# Scripts

## Clean and Prep Scripts
These scripts are designed to clean up and prepare your music files for tagging.

### Ensure Sorts
These scripts add Sort tags, based on existing tags, based on sort fields for bands or people.

### Remove Noise
This script removes common garbage tags for consistency.

### Only Genre
This script unsets any changes to all tags except for genre, so you can do a pure genre update pass. It is NOT exhaustive so take care with it if it needs adding to!

### Only Album
This script unsets any changes to all tags except for album related data, so you can do a pure album update pass. It is NOT exhaustive so take care with it if it needs adding to!

This is useful when you use one pass to set data for tracks that are available via scanning on compilations, for example, and then pass other data through an album.


## Genre Scripts
These scripts are designed to help you set genres and subgenres nicely.

### Genre Translations
This script will set genres and subgenres in a way that better suits the Serento taxonomy.

This is focussed on my own needs so is probably not perfect for everyone, but it is a good starting point for you to create your own genre translations.

Genres are grouped in parent / child and fusion relationships throughout the script.

A list of deliberately ignored and another for renamed genres is at the end. Any genres not covered by the script are written out to a **Comment [unused_genres]** tag so that you can adapt your own version of the script to handle that genre specifically.

### Append Genre
This script appends a genre to the existing genre tag, so you can add a new genre to the existing genre tag without overwriting it.

### Strip Genre
This script removes a genre from the existing genre tag, so you can remove a genre from the existing genre tag without overwriting it.

### Strip Dead Genres
This script removes any genres that are not in the Genre Translations from the existing genre tag (NOT Exhaustive - WIP).


## Release Types
The scripts in this folder are designed to help with creating custom releases where there is no official release available, or where you want to create a custom release for your own purposes.

### Init Single
This script is designed to create a single release from a single track, setting the album title, artist, and other relevant metadata.

### Init 12inch
This script is designed to create a 12inch release from a few tracks, setting the album title, artist, and other relevant metadata.

### Init Compilation
This script is designed to create a compilation release from multiple tracks, setting the album title, artist, and other relevant metadata.


## Classical Works
This section of scripts contains scripts for handling classical works, including setting work titles, composers, and other relevant metadata.

These are intended to work best with the Picard Clasical Extras Plugin, which is available from the Picard Plugin Manager.

### Ensure Classical Fields

I always run this first on all my classical files to make sure I have all the key fields - populating missing bits where I can.

### Create Full Album Work

This creates a classical work across a whole album - useful for complete pieces like a classical film score or a good starting point to then hand edit other pieces.

### Create Track Works

This creates a work / movement combination based on the track itself - Another good starting point to then manually tweak from - good time saver.

There is a Basic and Advanced verson of this script - the advanced version is more complex but handles more edge cases.

### Create Disc Works

This creates a work / movement combination based on the disc number - It's a hybrid between whole album and track based.

### Create Clean Movement Names (Ballet)

I made this for dealing with some Ballets where the movement names are often a bit messy and inconsistent. This script will clean them up and make them more uniform.

### Work Flattening

This ensures that any Classical Work data added is flattened rather than layered.

### Strip Classical Special Fields

If you want to make all the custom stuff from the Classical Extras Plugin go away (you forgot to turn it off on a Rock album for example) this is VERY handy.