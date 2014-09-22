The plugin will add these CSS classes to each post having a view, edit or comment restriction:

- `wpaa-view-restricted`
- `wpaa-edit-restricted`
- `wpaa-comment-restricted`
- `wpaa-view-POST_VIEW_CAPABILITY`
- `wpaa-edit-POST_EDIT_CAPABILITY`
- `wpaa-comment-POST_COMMENT_CAPABILITY`

... where POST_*_CAPABILITY is the capability required to perform the specified action, this means either a WordPress role or capability an a Access Area capability. 
E.g. a post entry with commenting only allowed for editors will have the class name `wpaa-comment-editor` attached to it. 
If you selected ‘Logged in users’ in the ‘Who can read' access property the capability name will be `read`, resulting in the class name `wpaa-*-read`. A WordPress rolename will be `administrator`, `editor`, `author`, `contributor` or `subscriber` (if you left the defult WP roles untouched). An Access Area will be in the form `userlabel_X_CAPNAME`, with X being the current Blog ID (always `1` on a single site install) and CAPNAME being a title safe form of the access area name. (You can get the full capability name in WP-Admin under Users -> Access Areas.)

Please note, that a user that has no access to let's say `undisclosed_1_foobar` will never see an element named `.wpaa-view-undisclosed_1_foobar`, but might very well see elements named `.wpaa-edit-undisclosed_1_foobar` or `.wpaa-comment-undisclosed_1_foobar` (if he has proper viewing access).

## Example
```
/* Make every post with a view restriction  */
.wpaa-view-restricted {
    opacity:0.7;
}
```

/* Put a note before every post commentable only by Access Area FooBar */
```
.wpaa-comment-undisclosed_1_foobar:before {
    content:'Commenting only for FooBars.';
}
```

