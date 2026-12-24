# Christmas Vinyl — GitHub Pages website

A static Christmas-themed vinyl music player. The playlist is controlled by the files in this repository, not by visitor uploads.

## Add your music

1. Put each audio file inside the `songs/` folder.
2. Open `songs.json` in the repository root.
3. Add one entry per song inside the `songs` array:

```json
{
  "songs": [
    {
      "title": "My Christmas Song",
      "artist": "Artist Name",
      "file": "songs/my-christmas-song.mp3"
    },
    {
      "title": "Another Song",
      "artist": "Another Artist",
      "file": "songs/another-song.mp3"
    }
  ]
}
```

4. Save/commit the audio files and `songs.json` to GitHub. GitHub Pages will publish the updated playlist.

**Important:** The `file` value must match the audio filename and folder path exactly, including capital letters. Use simple filenames without spaces where possible.

## Publish with GitHub Pages

1. Create a new GitHub repository, for example `christmas-vinyl`.
2. Upload all the contents of this folder to the repository root: `index.html`, `songs.json`, `songs/`, and `.nojekyll`.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then click **Save**.
6. Wait for GitHub Pages to publish. Your site address will look like `https://YOUR-USERNAME.github.io/christmas-vinyl/`.

## Notes

- Visitors all see the same playlist defined in `songs.json`.
- Visitors can play, pause, skip, seek, and adjust volume.
- Browsers generally require a visitor to press Play before audio starts.
- GitHub repositories and GitHub Pages are public-facing. Only upload audio you own or have permission to distribute.
- Check GitHub's current file-size and bandwidth limits before uploading large music libraries. GitHub is not intended as a large-scale audio streaming host.
