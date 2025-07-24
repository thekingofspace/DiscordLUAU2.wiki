Usually these are auto created via the ClassConstructor

# `User`
```lua
{
    Username: string,
    Display_Name: string?,
    UserId: string | number,
    Discriminator: string,
    bot: boolean,
    ColorData: {
    Accent: number?,
    Banner_Color: number?
  },
    ImageData: {
    Avatar: string?,
    Banner: string?
  }
}
```

# `Message`

```lua
{
  Content: string,
  Time: string,
  Type: number,
  pinned: boolean,
  ID: string,
  components: any,
  Pings: { [number]: any },
  Roles_Pinged: { [number]: string },
  Everyone: boolean,
  Files: {
    {
      Type: string,
      FileName: string,
      Meta: {
        id: string,
        url: string,
        placeholder: boolean
      },
      Proxy: string
    }
  }
}
```
