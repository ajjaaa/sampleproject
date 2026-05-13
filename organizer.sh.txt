#!/bin/bash

mkdir -p Images
mkdir -p Documents
mkdir -p Scripts

for file in *.jpg *.png
do
    if [ -f "$file" ]; then
        mv "$file" Images/
    fi
done

for file in *.txt *.pdf
do
    if [ -f "$file" ]; then
        mv "$file" Documents/
    fi
done

for file in *.sh *.py
do
    if [ -f "$file" ]; then
        mv "$file" Scripts/
    fi
done

echo "Files organized successfully!"