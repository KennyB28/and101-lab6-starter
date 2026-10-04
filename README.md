# Android Lab 6 - *Random Pets 2*

Submitted by: **Kenny Benton Jr.**

**Random Pets 2** is an app that fetches 20 random dog images from the Dog CEO API and displays them in a scrollable list using a RecyclerView.

Time spent: **3** hours spent in total

## Required Features

The following **required** functionality is completed:

- [x] Make a network request to a pet API using AsyncHttpClient and fetch 20 random images
- [x] Parse the JSON response and store the image URLs in a list
- [x] Set up a RecyclerView with a custom Adapter and ViewHolder
- [x] Display each image in its own RecyclerView item in a vertical list using Glide

## Optional Features

The following **optional** features are implemented:

- [x] Separate list items with dividers using DividerItemDecoration
- [x] Display a Toast showing the item's position when an image is tapped

## Video Walkthrough

Here's a walkthrough of implemented features:

[Video Walkthrough](https://drive.google.com/file/d/1rmTTvhRhQDoFlPj6C42WEmNkVXUH9ujh/view?usp=sharing)

## Notes

The project wouldn't import at first because the Gradle version wasn't compatible with JVM 25, so I switched the Gradle JVM to 21. After updating the API call to return 20 images, Glide failed to load anything because the response was now a list of URLs instead of a single URL. Moving the image loading into the RecyclerView adapter fixed that.

## License

    Copyright 2026 Kenny Benton Jr.

    Licensed under the Apache License, Version 2.0 (the "License");
    you may not use this file except in compliance with the License.
    You may obtain a copy of the License at

        http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS,
    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    See the License for the specific language governing permissions and
    limitations under the License.
