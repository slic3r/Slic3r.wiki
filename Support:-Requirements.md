Stub page to capture the general and specific requirements for printing support material.
Every statement with a bolded **shall** represents a testable requirement.

* Support material **shall** be generated if `support_material_enable` == True.
* Support material contact area with printbed **shall** have a minimum length and a minimum defined width.
    * Support material generation **shall** adhere to the minimum and maximum widths.
* Support material **shall** be generated for all areas that contain unsupported perimeters.
    * Unsupported perimeters **shall** be defined as having `overhang_percentange` or more of the perimeter 
      width that does not have another extrusion type directly below.
* The distance from the top of the support to the bottom of the supported structure **shall** be defined as `contact_distance_z`.
* The bottom interface of support material with another extrusion beneath it **shall** be separated by a distance of `bottom_interface_z` from the top of the underlying extrusion.
* Intermediate support material (between interfaces) **shall** be extruded at a layer height of `maximum_support_layer_height`.
    * `maximum_support_layer_height` **shall** have a default value equal to `nozzle_diameter` * 0.8.