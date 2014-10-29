- New(*Config) *Client

Pretty straightforward?

- DefaultClient

Reads from ENV and is automatically created on first time use

- CaptureError, CaptureMessage (propagates to DefaultClient.X)

- (*Client) Handler(http.Handler) http.Handler

Yep.

- (*Client) CaptureError(err error) error

Should return the response from Opbeat as well?

- (*Client) CaptureMessage(msg string) error

Same as the other capture method.