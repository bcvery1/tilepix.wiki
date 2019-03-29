Tile layers are great for drawing images, however you'll often want to prevent your player passing certain areas.  Collision detection should be done with an object layer.

Note: this page is work-in-progress, however the following basic example shows how to get objects from a map.

If you have objects in your map, you can retrieve them like this:
```go
package main

func main() {
  // Do not ignore errors normally!
  m, _ := tilepix.Read("MyMap.tmx")

  var rectangles []pixel.Rect
  var circles []pixel.Circle

  for _, obj := range m.GetObjectLayerByName("Object Layer 1").Objects {
    fmt.Println(obj)

    if obj.GetType() == tilepix.RectangleObj {
      r, _ := obj.GetRect()
      rectangles = append(rectangles, r)
    }

    if obj.GetType() == tilepix.EllipseObj {
      c, _ := obj.GetEllipse()
      circles = append(circles, c)
    }
  }

  fmt.Printf("Rectangles: %v\n", rectangles)
  fmt.Printf("Circles: %v\n", circles)
}
```