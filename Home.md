# Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public The MIT `[`License`](#_l_i_c_e_n_s_e_8txt_1a8df284531fa4e8c4832111d161b918e2)`(MIT)`            | 
`public The MIT free of to any person obtaining a `[`copy`](#_l_i_c_e_n_s_e_8txt_1aff1d4c6b756ebf691fa44a0904f68658)` of this software and associated documentation `[`files`](#_l_i_c_e_n_s_e_8txt_1abdb4f4971cf029244bb81834ee9b393d)`(the"Software")`            | 
`namespace `[`BGC::DataStructures`](#namespace_b_g_c_1_1_data_structures) | 
`namespace `[`BGC::DataStructures::Generic`](#namespace_b_g_c_1_1_data_structures_1_1_generic) | 
`namespace `[`BGC::Extensions`](#namespace_b_g_c_1_1_extensions) | 
`namespace `[`BGC::IO`](#namespace_b_g_c_1_1_i_o) | 
`namespace `[`BGC::IO::Logging`](#namespace_b_g_c_1_1_i_o_1_1_logging) | 
`namespace `[`BGC::MonoUtility`](#namespace_b_g_c_1_1_mono_utility) | 
`namespace `[`BGC::StateMachine`](#namespace_b_g_c_1_1_state_machine) | 
`namespace `[`BGC::Tests`](#namespace_b_g_c_1_1_tests) | 
`namespace `[`BGC::UI`](#namespace_b_g_c_1_1_u_i) | 
`namespace `[`BGC::Utility`](#namespace_b_g_c_1_1_utility) | 
`namespace `[`BGC::Utility::FileBrowser`](#namespace_b_g_c_1_1_utility_1_1_file_browser) | 
`namespace `[`BGC::Utility::Inspector`](#namespace_b_g_c_1_1_utility_1_1_inspector) | 
`namespace `[`BGC::Utility::Math`](#namespace_b_g_c_1_1_utility_1_1_math) | 
`namespace `[`BGC::Utility::Unity`](#namespace_b_g_c_1_1_utility_1_1_unity) | 
`namespace `[`BGC::Web`](#namespace_b_g_c_1_1_web) | 
`namespace `[`BGC::Web::Utility`](#namespace_b_g_c_1_1_web_1_1_utility) | 
`namespace `[`LightJson`](#namespace_light_json) | 
`namespace `[`LightJson::Serialization`](#namespace_light_json_1_1_serialization) | 
`class `[`BGC::Web::AWSServer::BodyKeys`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1_1_body_keys) | 
`class `[`Exception`](#class_exception) | 
`class `[`BGC::Web::AWSServer::HeaderKeys`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1_1_header_keys) | 
`class `[`ICollection`](#class_i_collection) | 
`class `[`IDisposable`](#class_i_disposable) | 
`class `[`IEnumerable`](#class_i_enumerable) | 
`class `[`IEnumerable< KeyValuePair< string, JsonValue >>`](#class_i_enumerable_3_01_key_value_pair_3_01string_00_01_json_value_01_4_4) | 
`class `[`IEnumerator`](#class_i_enumerator) | 
`class `[`IntListContainerTests`](#class_int_list_container_tests) | 
`class `[`LightJson::JsonArray::JsonArrayDebugView`](#class_light_json_1_1_json_array_1_1_json_array_debug_view) | 
`class `[`LightJson::JsonObject::JsonObjectDebugView`](#class_light_json_1_1_json_object_1_1_json_object_debug_view) | 
`class `[`LightJson::JsonValue::JsonValueDebugView`](#class_light_json_1_1_json_value_1_1_json_value_debug_view) | 
`class `[`LightJson::JsonObject::JsonObjectDebugView::KeyValuePair`](#class_light_json_1_1_json_object_1_1_json_object_debug_view_1_1_key_value_pair) | 
`class `[`MonoBehaviour`](#class_mono_behaviour) | 
`class `[`PropertyAttribute`](#class_property_attribute) | 
`class `[`BGC::Utility::BgcToJson::RequiredFields`](#class_b_g_c_1_1_utility_1_1_bgc_to_json_1_1_required_fields) | 

## Members

#### `public The MIT `[`License`](#_l_i_c_e_n_s_e_8txt_1a8df284531fa4e8c4832111d161b918e2)`(MIT)` 

#### `public The MIT free of to any person obtaining a `[`copy`](#_l_i_c_e_n_s_e_8txt_1aff1d4c6b756ebf691fa44a0904f68658)` of this software and associated documentation `[`files`](#_l_i_c_e_n_s_e_8txt_1abdb4f4971cf029244bb81834ee9b393d)`(the"Software")` 

# namespace `BGC::DataStructures` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`BGC::DataStructures::EnumListContainer`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container) | A Serializeable List<EnumType> for 2D lists
`class `[`BGC::DataStructures::IntListContainer`](#class_b_g_c_1_1_data_structures_1_1_int_list_container) | A Serializeable List<int> for 2D Lists

# class `BGC::DataStructures::EnumListContainer` 

```
class BGC::DataStructures::EnumListContainer
  : public BGC.DataStructures.IntListContainer
```  

A Serializeable List<EnumType> for 2D lists

#### Parameters
* `TEnum`

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public new `[`EnumListContainer`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container)`< TEnum > `[`Clone`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container_1a1ca60af76ea5b23b90d92a894ca3800b) | 
`public new TEnum `[`RandomValue`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container_1a2da0c1e559dc897c800888895571648c) | 
`public inline  `[`EnumListContainer`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container_1a931b4aade3f1719bad4c65062631693a)`(List< int > list)` | Constructor from raw int enum values
`public inline  `[`EnumListContainer`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container_1a113bcc829748adcc5e45cc3611f70ba4)`(List< TEnum > list)` | Constructor from List of enum values
`public inline  `[`EnumListContainer`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container_1a3d2139cdba1e83151fa54138a04faaf2)`(`[`JsonArray`](#class_light_json_1_1_json_array)` json)` | Constructor from a JsonArray of Ints
`public inline  `[`EnumListContainer`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container_1aa18a6f784057a295c4c8990c19bcd881)`(`[`JsonArray`](#class_light_json_1_1_json_array)` json,`[`EnumSerialization`](#class_b_g_c_1_1_utility_1_1_enum_serialization)` serialization)` | Constructor from a JsonArray of EnumStrings
`public inline  `[`EnumListContainer`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container_1a50407b5e6db23c812de27116bb176ca3)`()` | Default constructor
`public inline void `[`Add`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container_1a655dead9369d0c0587edb6433fd8cd34)`(TEnum element)` | Adds an element of type TEnum to a list
`public inline bool `[`Remove`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container_1ac5b84a0a096c6dc3f4b334b936bf2d0b)`(TEnum element)` | Removes an element of type TEnum from a list
`public inline bool `[`Remove`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container_1add62d8fc6aabedb1eeeb83fa743442d3)`(`[`EnumListContainer`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container)`< TEnum > elc)` | Remove all elements in another [EnumListContainer](#class_b_g_c_1_1_data_structures_1_1_enum_list_container) Returns false if failed to remove one element
`public inline void `[`Set`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container_1a635c7b9edaf41f0b211221fa364fcefa)`(List< TEnum > list)` | Set contained list
`public inline override bool `[`Equals`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container_1affbd1ac9befc014723f0c812468c14d1)`(object obj)` | Check if two EnumListContainers are equal
`public inline override int `[`GetHashCode`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container_1a186950541c595b74a0c7660edad9368d)`()` | Returns HashCode
`public inline bool `[`Contains`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container_1aaf60b4f0e9714075631007ea40bc294f)`(TEnum item)` | Check if the list contains an item
`public inline new `[`JsonArray`](#class_light_json_1_1_json_array)` `[`Serialize`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container_1ab0243d6461e9f4f132dce800898127ba)`()` | Serializes the list into a json array
`public inline Type `[`GetEnumType`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container_1a6a04c6922a1f2f727e5ae4a6334a6ccc)`()` | Returns the enum type

## Members

#### `public new `[`EnumListContainer`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container)`< TEnum > `[`Clone`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container_1a1ca60af76ea5b23b90d92a894ca3800b) 

#### `public new TEnum `[`RandomValue`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container_1a2da0c1e559dc897c800888895571648c) 

#### `public inline  `[`EnumListContainer`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container_1a931b4aade3f1719bad4c65062631693a)`(List< int > list)` 

Constructor from raw int enum values

#### Parameters
* `list`

#### `public inline  `[`EnumListContainer`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container_1a113bcc829748adcc5e45cc3611f70ba4)`(List< TEnum > list)` 

Constructor from List of enum values

#### Parameters
* `list`

#### `public inline  `[`EnumListContainer`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container_1a3d2139cdba1e83151fa54138a04faaf2)`(`[`JsonArray`](#class_light_json_1_1_json_array)` json)` 

Constructor from a JsonArray of Ints

#### Parameters
* `json`

#### `public inline  `[`EnumListContainer`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container_1aa18a6f784057a295c4c8990c19bcd881)`(`[`JsonArray`](#class_light_json_1_1_json_array)` json,`[`EnumSerialization`](#class_b_g_c_1_1_utility_1_1_enum_serialization)` serialization)` 

Constructor from a JsonArray of EnumStrings

#### Parameters
* `json` 
* `serialization`

#### `public inline  `[`EnumListContainer`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container_1a50407b5e6db23c812de27116bb176ca3)`()` 

Default constructor

#### `public inline void `[`Add`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container_1a655dead9369d0c0587edb6433fd8cd34)`(TEnum element)` 

Adds an element of type TEnum to a list

#### Parameters
* `element`

#### `public inline bool `[`Remove`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container_1ac5b84a0a096c6dc3f4b334b936bf2d0b)`(TEnum element)` 

Removes an element of type TEnum from a list

#### Parameters
* `element` 

#### Returns

#### `public inline bool `[`Remove`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container_1add62d8fc6aabedb1eeeb83fa743442d3)`(`[`EnumListContainer`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container)`< TEnum > elc)` 

Remove all elements in another [EnumListContainer](#class_b_g_c_1_1_data_structures_1_1_enum_list_container) Returns false if failed to remove one element

#### Parameters
* `elc` 

#### Returns

#### `public inline void `[`Set`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container_1a635c7b9edaf41f0b211221fa364fcefa)`(List< TEnum > list)` 

Set contained list

#### Parameters
* `list`

#### `public inline override bool `[`Equals`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container_1affbd1ac9befc014723f0c812468c14d1)`(object obj)` 

Check if two EnumListContainers are equal

#### Parameters
* `obj` 

#### Returns

#### `public inline override int `[`GetHashCode`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container_1a186950541c595b74a0c7660edad9368d)`()` 

Returns HashCode

#### Returns

#### `public inline bool `[`Contains`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container_1aaf60b4f0e9714075631007ea40bc294f)`(TEnum item)` 

Check if the list contains an item

#### Parameters
* `item` 

#### Returns

#### `public inline new `[`JsonArray`](#class_light_json_1_1_json_array)` `[`Serialize`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container_1ab0243d6461e9f4f132dce800898127ba)`()` 

Serializes the list into a json array

#### Returns

#### `public inline Type `[`GetEnumType`](#class_b_g_c_1_1_data_structures_1_1_enum_list_container_1a6a04c6922a1f2f727e5ae4a6334a6ccc)`()` 

Returns the enum type

#### Returns

# class `BGC::DataStructures::IntListContainer` 

A Serializeable List<int> for 2D Lists

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public List< int > `[`list`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1a77892299791ee5b86337a1f63cd95664) | 
`public `[`IntListContainer`](#class_b_g_c_1_1_data_structures_1_1_int_list_container)` `[`Clone`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1ac5ec378229bc24f611379f0aa24208ca) | 
`public int `[`RandomValue`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1acd85d1ff273e6ff082375d8be43b5aef) | 
`public int `[`Count`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1a22ea25667a2fff87bbb69df0e8ebbeb6) | 
`public inline  `[`IntListContainer`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1adffaf925447068524ab2548aeccc8b29)`(List< int > list)` | Constructor from a List
`public inline  `[`IntListContainer`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1a3f74dbd12d33310525a87c0d6102a227)`(`[`JsonArray`](#class_light_json_1_1_json_array)` json)` | Constructor from a JsonArray
`public inline  `[`IntListContainer`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1a37c1b64278c8b87b91d6aaec927f5eb3)`()` | Default constructor
`public inline void `[`Add`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1a8ed9acd2f46f1624755ddb333fde6fd6)`(int element)` | Adds an element to a list
`public inline void `[`RemoveAt`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1ab64c021b4d2f4568f4c8a7e9bbecd68f)`(int index)` | Removes an element at specified index
`public inline bool `[`Remove`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1a8450df78a006cd063a8ce2bc277dabc4)`(int element)` | Remove an element from a list
`public inline bool `[`Remove`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1a63c20ddf504d9d1b732f5a9861842ac4)`(`[`IntListContainer`](#class_b_g_c_1_1_data_structures_1_1_int_list_container)` lw)` | Remove all elements in another [IntListContainer](#class_b_g_c_1_1_data_structures_1_1_int_list_container) Returns false if failed to remove one element
`public inline void `[`Set`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1a02dea08cd904304876879f2e9b740ff5)`(List< int > list)` | Set contained list
`public inline override bool `[`Equals`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1a069fd6cf1aba297be481a616c7cf3fc0)`(object obj)` | Check if two IntListContainers are equal
`public inline override int `[`GetHashCode`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1a182072698622fbc77882a9833a185931)`()` | Returns HashCode
`public inline void `[`PrintSelf`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1a8bca479220dac7a07f349ac1aae3839c)`()` | Debug.Log to print out all values of the list
`public inline bool `[`Contains`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1a804b52f23abfb1e691cf8dc4ff3a553c)`(int item)` | Check if the list Contains an item
`public inline `[`JsonArray`](#class_light_json_1_1_json_array)` `[`Serialize`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1a096fc1fbae4fcac6c4fd75897c68dbe5)`()` | Serializes the list into a json array
`protected inline void `[`Deserialize`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1aa9e308685803d0f5a7c10a7fce118618)`(`[`JsonArray`](#class_light_json_1_1_json_array)` array)` | Sets the list to a deserialized JsonArray

## Members

#### `public List< int > `[`list`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1a77892299791ee5b86337a1f63cd95664) 

#### `public `[`IntListContainer`](#class_b_g_c_1_1_data_structures_1_1_int_list_container)` `[`Clone`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1ac5ec378229bc24f611379f0aa24208ca) 

#### `public int `[`RandomValue`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1acd85d1ff273e6ff082375d8be43b5aef) 

#### `public int `[`Count`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1a22ea25667a2fff87bbb69df0e8ebbeb6) 

#### `public inline  `[`IntListContainer`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1adffaf925447068524ab2548aeccc8b29)`(List< int > list)` 

Constructor from a List

#### Parameters
* `list`

#### `public inline  `[`IntListContainer`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1a3f74dbd12d33310525a87c0d6102a227)`(`[`JsonArray`](#class_light_json_1_1_json_array)` json)` 

Constructor from a JsonArray

#### Parameters
* `json`

#### `public inline  `[`IntListContainer`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1a37c1b64278c8b87b91d6aaec927f5eb3)`()` 

Default constructor

#### `public inline void `[`Add`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1a8ed9acd2f46f1624755ddb333fde6fd6)`(int element)` 

Adds an element to a list

#### Parameters
* `element`

#### `public inline void `[`RemoveAt`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1ab64c021b4d2f4568f4c8a7e9bbecd68f)`(int index)` 

Removes an element at specified index

#### Parameters
* `index`

#### `public inline bool `[`Remove`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1a8450df78a006cd063a8ce2bc277dabc4)`(int element)` 

Remove an element from a list

#### Parameters
* `element` 

#### Returns

#### `public inline bool `[`Remove`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1a63c20ddf504d9d1b732f5a9861842ac4)`(`[`IntListContainer`](#class_b_g_c_1_1_data_structures_1_1_int_list_container)` lw)` 

Remove all elements in another [IntListContainer](#class_b_g_c_1_1_data_structures_1_1_int_list_container) Returns false if failed to remove one element

#### Parameters
* `lw` 

#### Returns

#### `public inline void `[`Set`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1a02dea08cd904304876879f2e9b740ff5)`(List< int > list)` 

Set contained list

#### Parameters
* `list`

#### `public inline override bool `[`Equals`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1a069fd6cf1aba297be481a616c7cf3fc0)`(object obj)` 

Check if two IntListContainers are equal

#### Parameters
* `obj` 

#### Returns

#### `public inline override int `[`GetHashCode`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1a182072698622fbc77882a9833a185931)`()` 

Returns HashCode

#### Returns

#### `public inline void `[`PrintSelf`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1a8bca479220dac7a07f349ac1aae3839c)`()` 

Debug.Log to print out all values of the list

#### `public inline bool `[`Contains`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1a804b52f23abfb1e691cf8dc4ff3a553c)`(int item)` 

Check if the list Contains an item

#### Parameters
* `item` 

#### Returns

#### `public inline `[`JsonArray`](#class_light_json_1_1_json_array)` `[`Serialize`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1a096fc1fbae4fcac6c4fd75897c68dbe5)`()` 

Serializes the list into a json array

#### Returns

#### `protected inline void `[`Deserialize`](#class_b_g_c_1_1_data_structures_1_1_int_list_container_1aa9e308685803d0f5a7c10a7fce118618)`(`[`JsonArray`](#class_light_json_1_1_json_array)` array)` 

Sets the list to a deserialized JsonArray

#### Parameters
* `array`

# namespace `BGC::DataStructures::Generic` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`BGC::DataStructures::Generic::DepletableBag`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag) | An unstable-sort set structure that acts as a select-without-replace bag.
`class `[`BGC::DataStructures::Generic::DepletableList`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list) | A depletable/refillable set with an underlying list and defined order.
`class `[`BGC::DataStructures::Generic::RingBuffer`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer) | Statically-sized ring buffer container.
`class `[`BGC::DataStructures::Generic::RingBufferEnum`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_enum) | [RingBuffer](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer) Enumerator class to enable proper list navigation.
`struct `[`BGC::DataStructures::Generic::Node`](#struct_b_g_c_1_1_data_structures_1_1_generic_1_1_node) | [Generic](#namespace_b_g_c_1_1_data_structures_1_1_generic)[Node](#struct_b_g_c_1_1_data_structures_1_1_generic_1_1_node) for generating tree structure

# class `BGC::DataStructures::Generic::DepletableBag` 

```
class BGC::DataStructures::Generic::DepletableBag
  : public BGC::DataStructures::Generic::IDepletable< T >
```  

An unstable-sort set structure that acts as a select-without-replace bag.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`DepletableBag`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1a0fb80d2729ddd4ec7fe535a8cf936d93)`()` | 
`public inline  `[`DepletableBag`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1aece2455c60dc6ed25f627a545814b8af)`(`[`IEnumerable`](#class_i_enumerable)`< T > values,bool autoRefill)` | 
`public inline T `[`PopNext`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1a538c9ac61edb58a86a59a505b899d424)`()` | Removes and returns the next value in the [IDepletable](#interface_b_g_c_1_1_data_structures_1_1_generic_1_1_i_depletable)
`public inline bool `[`TryPopNext`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1a266615a1ea0c824256b50d5a95fc275f)`(out T value)` | Removes the next value in the [IDepletable](#interface_b_g_c_1_1_data_structures_1_1_generic_1_1_i_depletable), if possible, and returns success
`public inline void `[`Reset`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1a7a68ddb13f38ef242a3a25b33e89b7d5)`()` | Fills the bag back up.
`public inline bool `[`DepleteValue`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1acf49fae3f246c9398538f121667ac8a6)`(T value)` | Mark the first instance of value as depleted
`public inline bool `[`DepleteAllValue`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1afff7ddbfcc14bfdf70729f5e78cffc2c)`(T value)` | Mark all instances of value as depleted
`public inline bool `[`ContainsAnywhere`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1ad8833537e13a667a064e05428b6193c1)`(T value)` | Seaches active and depeleted items for value
`public inline IList< T > `[`GetAvailable`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1abc23d5cda5548142c9fd2f465c641f08)`()` | Returns a list of available items
`public inline void `[`CopyAllTo`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1a8c18ae7f5067040c92ea4ba8dde35ff4)`(T[] array,int arrayIndex)` | Copies active and depleted values
`public inline void `[`Add`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1a67de89d7f9e36103333ad06ccd5d9521)`(T value)` | 
`public inline void `[`Clear`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1af49a6485db88601f00d4a9bbf983722c)`()` | 
`public inline bool `[`Contains`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1aecb8256452754343679a716f14964f3d)`(T value)` | 
`public inline void `[`CopyTo`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1a560a591b5563dc98eb09f819e5fc1bcc)`(T[] dest,int destIndex)` | 
`public inline bool `[`Remove`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1aed0041ebeb097e0280b6c851d239979d)`(T item)` | 
`public inline `[`IEnumerator`](#class_i_enumerator)`< T > `[`GetEnumerator`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1a21089391ec94779c0ae93ca36b1f4c59)`()` | 
`protected List< T > `[`values`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1a0dbf26ad9db841cb8029feacf2112a8e) | 
`protected int `[`availableCount`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1a40f8efa9d47a0b281f5df439f7d2c984) | 

## Members

#### `public inline  `[`DepletableBag`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1a0fb80d2729ddd4ec7fe535a8cf936d93)`()` 

#### `public inline  `[`DepletableBag`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1aece2455c60dc6ed25f627a545814b8af)`(`[`IEnumerable`](#class_i_enumerable)`< T > values,bool autoRefill)` 

#### `public inline T `[`PopNext`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1a538c9ac61edb58a86a59a505b899d424)`()` 

Removes and returns the next value in the [IDepletable](#interface_b_g_c_1_1_data_structures_1_1_generic_1_1_i_depletable)

#### `public inline bool `[`TryPopNext`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1a266615a1ea0c824256b50d5a95fc275f)`(out T value)` 

Removes the next value in the [IDepletable](#interface_b_g_c_1_1_data_structures_1_1_generic_1_1_i_depletable), if possible, and returns success

#### `public inline void `[`Reset`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1a7a68ddb13f38ef242a3a25b33e89b7d5)`()` 

Fills the bag back up.

#### `public inline bool `[`DepleteValue`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1acf49fae3f246c9398538f121667ac8a6)`(T value)` 

Mark the first instance of value as depleted

#### `public inline bool `[`DepleteAllValue`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1afff7ddbfcc14bfdf70729f5e78cffc2c)`(T value)` 

Mark all instances of value as depleted

#### `public inline bool `[`ContainsAnywhere`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1ad8833537e13a667a064e05428b6193c1)`(T value)` 

Seaches active and depeleted items for value

#### `public inline IList< T > `[`GetAvailable`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1abc23d5cda5548142c9fd2f465c641f08)`()` 

Returns a list of available items

#### `public inline void `[`CopyAllTo`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1a8c18ae7f5067040c92ea4ba8dde35ff4)`(T[] array,int arrayIndex)` 

Copies active and depleted values

#### `public inline void `[`Add`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1a67de89d7f9e36103333ad06ccd5d9521)`(T value)` 

#### `public inline void `[`Clear`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1af49a6485db88601f00d4a9bbf983722c)`()` 

#### `public inline bool `[`Contains`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1aecb8256452754343679a716f14964f3d)`(T value)` 

#### `public inline void `[`CopyTo`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1a560a591b5563dc98eb09f819e5fc1bcc)`(T[] dest,int destIndex)` 

#### `public inline bool `[`Remove`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1aed0041ebeb097e0280b6c851d239979d)`(T item)` 

#### `public inline `[`IEnumerator`](#class_i_enumerator)`< T > `[`GetEnumerator`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1a21089391ec94779c0ae93ca36b1f4c59)`()` 

#### `protected List< T > `[`values`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1a0dbf26ad9db841cb8029feacf2112a8e) 

#### `protected int `[`availableCount`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_bag_1a40f8efa9d47a0b281f5df439f7d2c984) 

# class `BGC::DataStructures::Generic::DepletableList` 

```
class BGC::DataStructures::Generic::DepletableList
  : public BGC::DataStructures::Generic::IDepletable< T >
```  

A depletable/refillable set with an underlying list and defined order.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`DepletableList`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1a4c367ac89f0fea68ba11140d207939e9)`()` | 
`public inline  `[`DepletableList`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1a0a0c0b6f17fa536c63822e306c95bafe)`(`[`IEnumerable`](#class_i_enumerable)`< T > values,bool autoRefill)` | 
`public inline T `[`PopNext`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1a874aabe9a70c14eb60d841e888b31690)`()` | Removes and returns the next value in the [IDepletable](#interface_b_g_c_1_1_data_structures_1_1_generic_1_1_i_depletable)
`public inline bool `[`TryPopNext`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1ad8e7a9cb02134e79ce2ed44926cf7b21)`(out T value)` | Removes the next value in the [IDepletable](#interface_b_g_c_1_1_data_structures_1_1_generic_1_1_i_depletable), if possible, and returns success
`public inline void `[`Reset`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1a837ebb266fe5f18a3db7517f10556c7e)`()` | Fills the bag back up.
`public inline bool `[`DepleteValue`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1a4a6050ed7e27ee9c2b3d5884e6306d21)`(T value)` | Mark the first instance of value as depleted
`public inline bool `[`DepleteAllValue`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1ad6aafe7e060802f8abe2d7420db5ffa7)`(T value)` | Mark all instances of value as depleted
`public inline bool `[`ContainsAnywhere`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1a59f4da7e67d3ef230d0a79fd09b5e791)`(T value)` | Seaches active and depeleted items for value
`public inline IList< T > `[`GetAvailable`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1abb828e1b69516b4fd894d0f65a4ade9c)`()` | Returns a list of available items
`public inline void `[`CopyAllTo`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1a8fc1b92b7810ac0a2e8673f7285c22f2)`(T[] array,int arrayIndex)` | Copies active and depleted values
`public inline void `[`Add`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1a3c9e0ac82398d5a1fc4916ced2498a3f)`(T value)` | 
`public inline void `[`Clear`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1a75518e573378927236ec38a097119f47)`()` | 
`public inline bool `[`Contains`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1af20950661b0db33dd8c3bbc98c190e2e)`(T value)` | 
`public inline void `[`CopyTo`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1a4a963708660b6d8f6c64aae50873764b)`(T[] dest,int destIndex)` | 
`public inline bool `[`Remove`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1a619adff84409fbd2acfa21ba48b815dc)`(T item)` | 
`public inline `[`IEnumerator`](#class_i_enumerator)`< T > `[`GetEnumerator`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1af5e69cbace8ba059dc0f641e941f171c)`()` | 
`protected List< T > `[`values`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1a9f6871b3fed8430f280f1403e64ad379) | 
`protected List< bool > `[`valueDepleted`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1a4440d079ee95f5d24ef65ef88a9adcb7) | 
`protected int `[`currentIndex`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1a8c4fd04df84acbf5c3810825b07268a8) | 

## Members

#### `public inline  `[`DepletableList`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1a4c367ac89f0fea68ba11140d207939e9)`()` 

#### `public inline  `[`DepletableList`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1a0a0c0b6f17fa536c63822e306c95bafe)`(`[`IEnumerable`](#class_i_enumerable)`< T > values,bool autoRefill)` 

#### `public inline T `[`PopNext`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1a874aabe9a70c14eb60d841e888b31690)`()` 

Removes and returns the next value in the [IDepletable](#interface_b_g_c_1_1_data_structures_1_1_generic_1_1_i_depletable)

#### `public inline bool `[`TryPopNext`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1ad8e7a9cb02134e79ce2ed44926cf7b21)`(out T value)` 

Removes the next value in the [IDepletable](#interface_b_g_c_1_1_data_structures_1_1_generic_1_1_i_depletable), if possible, and returns success

#### `public inline void `[`Reset`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1a837ebb266fe5f18a3db7517f10556c7e)`()` 

Fills the bag back up.

#### `public inline bool `[`DepleteValue`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1a4a6050ed7e27ee9c2b3d5884e6306d21)`(T value)` 

Mark the first instance of value as depleted

#### `public inline bool `[`DepleteAllValue`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1ad6aafe7e060802f8abe2d7420db5ffa7)`(T value)` 

Mark all instances of value as depleted

#### `public inline bool `[`ContainsAnywhere`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1a59f4da7e67d3ef230d0a79fd09b5e791)`(T value)` 

Seaches active and depeleted items for value

#### `public inline IList< T > `[`GetAvailable`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1abb828e1b69516b4fd894d0f65a4ade9c)`()` 

Returns a list of available items

#### `public inline void `[`CopyAllTo`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1a8fc1b92b7810ac0a2e8673f7285c22f2)`(T[] array,int arrayIndex)` 

Copies active and depleted values

#### `public inline void `[`Add`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1a3c9e0ac82398d5a1fc4916ced2498a3f)`(T value)` 

#### `public inline void `[`Clear`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1a75518e573378927236ec38a097119f47)`()` 

#### `public inline bool `[`Contains`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1af20950661b0db33dd8c3bbc98c190e2e)`(T value)` 

#### `public inline void `[`CopyTo`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1a4a963708660b6d8f6c64aae50873764b)`(T[] dest,int destIndex)` 

#### `public inline bool `[`Remove`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1a619adff84409fbd2acfa21ba48b815dc)`(T item)` 

#### `public inline `[`IEnumerator`](#class_i_enumerator)`< T > `[`GetEnumerator`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1af5e69cbace8ba059dc0f641e941f171c)`()` 

#### `protected List< T > `[`values`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1a9f6871b3fed8430f280f1403e64ad379) 

#### `protected List< bool > `[`valueDepleted`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1a4440d079ee95f5d24ef65ef88a9adcb7) 

#### `protected int `[`currentIndex`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_depletable_list_1a8c4fd04df84acbf5c3810825b07268a8) 

# class `BGC::DataStructures::Generic::RingBuffer` 

```
class BGC::DataStructures::Generic::RingBuffer
  : public ICollection< T >
```  

Statically-sized ring buffer container.

#### Parameters
* `T`

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`RingBuffer`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_1a9da41afc28c2030a03b31bee89af2450)`(int bufferSize)` | Construct an empty ring buffer supporting bufferSize elements
`public inline  `[`RingBuffer`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_1ab1983252e354be69165b08b00761c485)`(`[`ICollection`](#class_i_collection)`< T > values,int bufferSize)` | Copy the list into a new buffer, optionally specify size.
`public inline void `[`Push`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_1a4ca1456bd2ee2c95bcfdc241ab56e1a8)`(T newValue)` | Add newValue to the end of the ringbuffer. Replaces the oldest member if at capacity.
`public inline void `[`Add`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_1ad52a2f74e4bef4b8e36453904e89a15e)`(T newValue)` | Add newValue to the end of the ringbuffer. Replaces the oldest member if at capacity.
`public inline void `[`Clear`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_1a6acd19d7890f35d8d83ad4ecd818cf3a)`()` | Clear the current items in the ring buffer. Doesn't resize or release buffer memory. Does release item handles.
`public inline bool `[`Contains`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_1a0b3c2f5d5e9e2a7d6d7ef55eed41a219)`(T value)` | Query the list for the argument value.
`public inline int `[`GetIndex`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_1a28db4f67f1ccad0719310d70e9258349)`(T value)` | Get the index of the argument value if it's present. Otherwise returns -1.
`public inline bool `[`Remove`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_1a4440ae854c6b2eb422d2818cd7e7a60b)`(T value)` | Removes the first element matching the argument value, if present, returns whether a value was removed.
`public inline void `[`RemoveAt`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_1a1599cf36708d9d4c7b679944f7f68f27)`(int index)` | Removes the item at index.
`public inline T `[`Pop`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_1a3503274ebfce37bf00735733725ec9f4)`()` | Removes and returns the item at the head (the newest).
`public inline T `[`PopBack`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_1a773f1edce239db1d8a1461d510388f83)`()` | Removes and returns the item at the tail (the oldest).
`public inline int `[`CountElement`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_1adf4a8e37a0933f5ac375c9ee19316c1e)`(T value)` | Returns the number of elements whose value match the argument.
`public inline void `[`CopyTo`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_1ad2d63662375f7d2faa6cc71189173f45)`(T[] dest,int destIndex)` | Copy the list to the dest array, using the destIndex as an offset to the destination.
`public inline void `[`Resize`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_1ab2e6f7439571d449480d3efa63f94a83)`(int bufferSize)` | Resize the buffer of this list to support bufferSize elements.
`public inline `[`RingBufferEnum`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_enum)`< T > `[`GetRingEnumerator`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_1a681b742d7e11fee5378a7bee41d64201)`()` | 
`public inline `[`IEnumerator`](#class_i_enumerator)`< T > `[`GetEnumerator`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_1a76e38603e1106f9d532cc4f28b6a8256)`()` | 

## Members

#### `public inline  `[`RingBuffer`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_1a9da41afc28c2030a03b31bee89af2450)`(int bufferSize)` 

Construct an empty ring buffer supporting bufferSize elements

#### Parameters
* `bufferSize`

#### `public inline  `[`RingBuffer`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_1ab1983252e354be69165b08b00761c485)`(`[`ICollection`](#class_i_collection)`< T > values,int bufferSize)` 

Copy the list into a new buffer, optionally specify size.

#### Parameters
* `values` 
* `bufferSize`

#### `public inline void `[`Push`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_1a4ca1456bd2ee2c95bcfdc241ab56e1a8)`(T newValue)` 

Add newValue to the end of the ringbuffer. Replaces the oldest member if at capacity.

#### Parameters
* `newValue`

#### `public inline void `[`Add`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_1ad52a2f74e4bef4b8e36453904e89a15e)`(T newValue)` 

Add newValue to the end of the ringbuffer. Replaces the oldest member if at capacity.

#### Parameters
* `newValue`

#### `public inline void `[`Clear`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_1a6acd19d7890f35d8d83ad4ecd818cf3a)`()` 

Clear the current items in the ring buffer. Doesn't resize or release buffer memory. Does release item handles.

#### `public inline bool `[`Contains`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_1a0b3c2f5d5e9e2a7d6d7ef55eed41a219)`(T value)` 

Query the list for the argument value.

#### Parameters
* `value` 

#### Returns

#### `public inline int `[`GetIndex`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_1a28db4f67f1ccad0719310d70e9258349)`(T value)` 

Get the index of the argument value if it's present. Otherwise returns -1.

#### Parameters
* `value` 

#### Returns

#### `public inline bool `[`Remove`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_1a4440ae854c6b2eb422d2818cd7e7a60b)`(T value)` 

Removes the first element matching the argument value, if present, returns whether a value was removed.

#### Parameters
* `value` 

#### Returns

#### `public inline void `[`RemoveAt`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_1a1599cf36708d9d4c7b679944f7f68f27)`(int index)` 

Removes the item at index.

#### Parameters
* `index` 

#### Parameters
* `IndexOutOfRangeException` Throws System.IndexOutOfRangeException if the index exceeds the available count.

#### `public inline T `[`Pop`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_1a3503274ebfce37bf00735733725ec9f4)`()` 

Removes and returns the item at the head (the newest).

#### Returns

#### `public inline T `[`PopBack`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_1a773f1edce239db1d8a1461d510388f83)`()` 

Removes and returns the item at the tail (the oldest).

#### Returns

#### `public inline int `[`CountElement`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_1adf4a8e37a0933f5ac375c9ee19316c1e)`(T value)` 

Returns the number of elements whose value match the argument.

#### Parameters
* `value` 

#### Returns

#### `public inline void `[`CopyTo`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_1ad2d63662375f7d2faa6cc71189173f45)`(T[] dest,int destIndex)` 

Copy the list to the dest array, using the destIndex as an offset to the destination.

#### Parameters
* `dest` 
* `destIndex`

#### `public inline void `[`Resize`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_1ab2e6f7439571d449480d3efa63f94a83)`(int bufferSize)` 

Resize the buffer of this list to support bufferSize elements.

#### Parameters
* `bufferSize`

#### `public inline `[`RingBufferEnum`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_enum)`< T > `[`GetRingEnumerator`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_1a681b742d7e11fee5378a7bee41d64201)`()` 

#### `public inline `[`IEnumerator`](#class_i_enumerator)`< T > `[`GetEnumerator`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_1a76e38603e1106f9d532cc4f28b6a8256)`()` 

# class `BGC::DataStructures::Generic::RingBufferEnum` 

```
class BGC::DataStructures::Generic::RingBufferEnum
  : public IEnumerator< T >
```  

[RingBuffer](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer) Enumerator class to enable proper list navigation.

#### Parameters
* `T`

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public T[] `[`values`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_enum_1aced3719f973c32a92dd47c99a314312c) | 
`public int `[`availableCount`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_enum_1a39e54d8d230f009cb5be9b483e482e64) | 
`public int `[`headIndex`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_enum_1a3570ac7440463ae0d11079205f9117d8) | 
`public inline  `[`RingBufferEnum`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_enum_1ab706f72efd0b06904803b1f207c34e95)`(T[] values,int availableCount,int headIndex)` | 
`public inline bool `[`MoveNext`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_enum_1a3010ce95836593eb2e46ae096c58a01b)`()` | 
`public inline void `[`Reset`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_enum_1a0523d09b74bc1671836b05f9614c003e)`()` | 

## Members

#### `public T[] `[`values`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_enum_1aced3719f973c32a92dd47c99a314312c) 

#### `public int `[`availableCount`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_enum_1a39e54d8d230f009cb5be9b483e482e64) 

#### `public int `[`headIndex`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_enum_1a3570ac7440463ae0d11079205f9117d8) 

#### `public inline  `[`RingBufferEnum`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_enum_1ab706f72efd0b06904803b1f207c34e95)`(T[] values,int availableCount,int headIndex)` 

#### `public inline bool `[`MoveNext`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_enum_1a3010ce95836593eb2e46ae096c58a01b)`()` 

#### `public inline void `[`Reset`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_enum_1a0523d09b74bc1671836b05f9614c003e)`()` 

# struct `BGC::DataStructures::Generic::Node` 

[Generic](#namespace_b_g_c_1_1_data_structures_1_1_generic)[Node](#struct_b_g_c_1_1_data_structures_1_1_generic_1_1_node) for generating tree structure

> Todo: : adding some functions to make this easier to use would be ideal 

#### Parameters
* `T`

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public T `[`Value`](#struct_b_g_c_1_1_data_structures_1_1_generic_1_1_node_1ae14312160354d6aca38e1894ec2d28d4) | 
`public List< `[`Node`](#struct_b_g_c_1_1_data_structures_1_1_generic_1_1_node)`< T > > `[`Children`](#struct_b_g_c_1_1_data_structures_1_1_generic_1_1_node_1ab1145124faa5fa1e52e4e4ae0572bf70) | 
`public inline  `[`Node`](#struct_b_g_c_1_1_data_structures_1_1_generic_1_1_node_1a2e205517ed1fe59ef7578910e590afa7)`(T value)` | Construct a node with no children
`public inline  `[`Node`](#struct_b_g_c_1_1_data_structures_1_1_generic_1_1_node_1a5f91d15b2b003718cf92d49cb426aedc)`(T value,List< `[`Node`](#struct_b_g_c_1_1_data_structures_1_1_generic_1_1_node)`< T >> children)` | Construct a node with a list of children
`public inline  `[`Node`](#struct_b_g_c_1_1_data_structures_1_1_generic_1_1_node_1adb2404ebfd2bd65714bbfeadf1e8e48e)`(T value,`[`Node`](#struct_b_g_c_1_1_data_structures_1_1_generic_1_1_node)`< T >[] children)` | Construct a node with an array of children

## Members

#### `public T `[`Value`](#struct_b_g_c_1_1_data_structures_1_1_generic_1_1_node_1ae14312160354d6aca38e1894ec2d28d4) 

#### `public List< `[`Node`](#struct_b_g_c_1_1_data_structures_1_1_generic_1_1_node)`< T > > `[`Children`](#struct_b_g_c_1_1_data_structures_1_1_generic_1_1_node_1ab1145124faa5fa1e52e4e4ae0572bf70) 

#### `public inline  `[`Node`](#struct_b_g_c_1_1_data_structures_1_1_generic_1_1_node_1a2e205517ed1fe59ef7578910e590afa7)`(T value)` 

Construct a node with no children

#### Parameters
* `value`

#### `public inline  `[`Node`](#struct_b_g_c_1_1_data_structures_1_1_generic_1_1_node_1a5f91d15b2b003718cf92d49cb426aedc)`(T value,List< `[`Node`](#struct_b_g_c_1_1_data_structures_1_1_generic_1_1_node)`< T >> children)` 

Construct a node with a list of children

#### Parameters
* `value` 
* `children`

#### `public inline  `[`Node`](#struct_b_g_c_1_1_data_structures_1_1_generic_1_1_node_1adb2404ebfd2bd65714bbfeadf1e8e48e)`(T value,`[`Node`](#struct_b_g_c_1_1_data_structures_1_1_generic_1_1_node)`< T >[] children)` 

Construct a node with an array of children

#### Parameters
* `value` 
* `children`

# namespace `BGC::Extensions` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`BGC::Extensions::ArrayExtensions`](#class_b_g_c_1_1_extensions_1_1_array_extensions) | 
`class `[`BGC::Extensions::ColorExtensions`](#class_b_g_c_1_1_extensions_1_1_color_extensions) | 
`class `[`BGC::Extensions::EnumListContainerExtensions`](#class_b_g_c_1_1_extensions_1_1_enum_list_container_extensions) | 
`class `[`BGC::Extensions::IntListContainerExtensions`](#class_b_g_c_1_1_extensions_1_1_int_list_container_extensions) | 
`class `[`BGC::Extensions::JsonExtensions`](#class_b_g_c_1_1_extensions_1_1_json_extensions) | 
`class `[`BGC::Extensions::ListExtension`](#class_b_g_c_1_1_extensions_1_1_list_extension) | Set of extensions for a list for easier use of ILists
`class `[`BGC::Extensions::StringExtensions`](#class_b_g_c_1_1_extensions_1_1_string_extensions) | 
`class `[`BGC::Extensions::Vector2Extension`](#class_b_g_c_1_1_extensions_1_1_vector2_extension) | Set of extensions for unity data structure Vector2

# class `BGC::Extensions::ArrayExtensions` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::Extensions::ColorExtensions` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::Extensions::EnumListContainerExtensions` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::Extensions::IntListContainerExtensions` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::Extensions::JsonExtensions` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::Extensions::ListExtension` 

Set of extensions for a list for easier use of ILists

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::Extensions::StringExtensions` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::Extensions::Vector2Extension` 

Set of extensions for unity data structure Vector2

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# namespace `BGC::IO` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`BGC::IO::DataManagement`](#class_b_g_c_1_1_i_o_1_1_data_management) | 
`class `[`BGC::IO::FileExtensions`](#class_b_g_c_1_1_i_o_1_1_file_extensions) | 
`class `[`BGC::IO::FilePath`](#class_b_g_c_1_1_i_o_1_1_file_path) | 
`class `[`BGC::IO::FileReader`](#class_b_g_c_1_1_i_o_1_1_file_reader) | 
`class `[`BGC::IO::FileWriter`](#class_b_g_c_1_1_i_o_1_1_file_writer) | 
`class `[`BGC::IO::LogDirectories`](#class_b_g_c_1_1_i_o_1_1_log_directories) | 
`class `[`BGC::IO::ParsingException`](#class_b_g_c_1_1_i_o_1_1_parsing_exception) | 
`class `[`BGC::IO::ResourceInfo`](#class_b_g_c_1_1_i_o_1_1_resource_info) | 
`class `[`BGC::IO::ResourceInfoConstructor`](#class_b_g_c_1_1_i_o_1_1_resource_info_constructor) | 
`class `[`BGC::IO::Utility`](#class_b_g_c_1_1_i_o_1_1_utility) | 

# class `BGC::IO::DataManagement` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::IO::FileExtensions` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public const string `[`JSON`](#class_b_g_c_1_1_i_o_1_1_file_extensions_1ace98f935e29aedccf39b8153441c7264) | 
`public const string `[`CSV`](#class_b_g_c_1_1_i_o_1_1_file_extensions_1a822d8f05b5b588d45a2b90236d2876b3) | 
`public const string `[`XML`](#class_b_g_c_1_1_i_o_1_1_file_extensions_1a4297a3c71675197f30f54e432175dabb) | 
`public const string `[`BGC`](#class_b_g_c_1_1_i_o_1_1_file_extensions_1abec966fc1936e2ad22be61407425888c) | 

## Members

#### `public const string `[`JSON`](#class_b_g_c_1_1_i_o_1_1_file_extensions_1ace98f935e29aedccf39b8153441c7264) 

#### `public const string `[`CSV`](#class_b_g_c_1_1_i_o_1_1_file_extensions_1a822d8f05b5b588d45a2b90236d2876b3) 

#### `public const string `[`XML`](#class_b_g_c_1_1_i_o_1_1_file_extensions_1a4297a3c71675197f30f54e432175dabb) 

#### `public const string `[`BGC`](#class_b_g_c_1_1_i_o_1_1_file_extensions_1abec966fc1936e2ad22be61407425888c) 

# class `BGC::IO::FilePath` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::IO::FileReader` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::IO::FileWriter` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::IO::LogDirectories` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public const string `[`LogsDirectory`](#class_b_g_c_1_1_i_o_1_1_log_directories_1a058fc982cd5afe02bbc12de81466f86d) | 
`public const string `[`S3StagingDirectory`](#class_b_g_c_1_1_i_o_1_1_log_directories_1a307bc1ae66c4861edf087672b05b0bdf) | 
`public const string `[`ExceptionsDirectory`](#class_b_g_c_1_1_i_o_1_1_log_directories_1a4de65b77b489fbef27bcc9a7c212baa5) | 
`public const string `[`S3PermanentDirectory`](#class_b_g_c_1_1_i_o_1_1_log_directories_1a8d79c25b7072ea0a12f26600c27b003b) | 
`public const string `[`ErrorLogsDirectory`](#class_b_g_c_1_1_i_o_1_1_log_directories_1ad2d538519b192baa56a4a2401b63f75e) | 

## Members

#### `public const string `[`LogsDirectory`](#class_b_g_c_1_1_i_o_1_1_log_directories_1a058fc982cd5afe02bbc12de81466f86d) 

#### `public const string `[`S3StagingDirectory`](#class_b_g_c_1_1_i_o_1_1_log_directories_1a307bc1ae66c4861edf087672b05b0bdf) 

#### `public const string `[`ExceptionsDirectory`](#class_b_g_c_1_1_i_o_1_1_log_directories_1a4de65b77b489fbef27bcc9a7c212baa5) 

#### `public const string `[`S3PermanentDirectory`](#class_b_g_c_1_1_i_o_1_1_log_directories_1a8d79c25b7072ea0a12f26600c27b003b) 

#### `public const string `[`ErrorLogsDirectory`](#class_b_g_c_1_1_i_o_1_1_log_directories_1ad2d538519b192baa56a4a2401b63f75e) 

# class `BGC::IO::ParsingException` 

```
class BGC::IO::ParsingException
  : public Exception
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public string `[`correctiveAction`](#class_b_g_c_1_1_i_o_1_1_parsing_exception_1aa93174bb22d95a6b5304dbaf3f9acbd3) | 
`public inline  `[`ParsingException`](#class_b_g_c_1_1_i_o_1_1_parsing_exception_1a25e959a6826174ef343b110d84162836)`(string message,string correctiveAction)` | 

## Members

#### `public string `[`correctiveAction`](#class_b_g_c_1_1_i_o_1_1_parsing_exception_1aa93174bb22d95a6b5304dbaf3f9acbd3) 

#### `public inline  `[`ParsingException`](#class_b_g_c_1_1_i_o_1_1_parsing_exception_1a25e959a6826174ef343b110d84162836)`(string message,string correctiveAction)` 

# class `BGC::IO::ResourceInfo` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::IO::ResourceInfoConstructor` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public const string `[`JsonFileStoragePath`](#class_b_g_c_1_1_i_o_1_1_resource_info_constructor_1ad3a6635cb42b0b513c77af6a6b4e40d1) | 
`public const string `[`ResourceInfoFile`](#class_b_g_c_1_1_i_o_1_1_resource_info_constructor_1a82f4391c34eddffc59209c737a4b115c) | 
`public const string `[`MetaExtension`](#class_b_g_c_1_1_i_o_1_1_resource_info_constructor_1a9b3fd2631f8a986c4f44533b31c4d570) | 
`public const char `[`CharPathSeparator`](#class_b_g_c_1_1_i_o_1_1_resource_info_constructor_1aa3e2aafd7e83624f71b35b0cf5c21fc0) | 
`public const string `[`PathSeparator`](#class_b_g_c_1_1_i_o_1_1_resource_info_constructor_1a9fbfd52ef3c0e66fc267be946e2fe587) | 

## Members

#### `public const string `[`JsonFileStoragePath`](#class_b_g_c_1_1_i_o_1_1_resource_info_constructor_1ad3a6635cb42b0b513c77af6a6b4e40d1) 

#### `public const string `[`ResourceInfoFile`](#class_b_g_c_1_1_i_o_1_1_resource_info_constructor_1a82f4391c34eddffc59209c737a4b115c) 

#### `public const string `[`MetaExtension`](#class_b_g_c_1_1_i_o_1_1_resource_info_constructor_1a9b3fd2631f8a986c4f44533b31c4d570) 

#### `public const char `[`CharPathSeparator`](#class_b_g_c_1_1_i_o_1_1_resource_info_constructor_1aa3e2aafd7e83624f71b35b0cf5c21fc0) 

#### `public const string `[`PathSeparator`](#class_b_g_c_1_1_i_o_1_1_resource_info_constructor_1a9fbfd52ef3c0e66fc267be946e2fe587) 

# class `BGC::IO::Utility` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# namespace `BGC::IO::Logging` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`BGC::IO::Logging::Logger`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logger) | 
`class `[`BGC::IO::Logging::LoggingKeys`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logging_keys) | 

# class `BGC::IO::Logging::Logger` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`Logger`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logger_1a4d113b8316468ca318a5678bfcd46088)`(string applicationName,string applicationVersion,string userName,int sessionNumber,int[] fileIndices,bool pushToServer,string delimiter)` | 
`public inline void `[`CloseFile`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logger_1ad80e25518f6a0ba4af943695cfed4d95)`()` | 
`public inline void `[`CloseFile`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logger_1aab02ab9100c828f71835b2499bb36d29)`(string userName,string organization,string study,string apiKey)` | 
`protected string `[`delimiter`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logger_1a3004e4c89ccf17420c790e9401a3bb6e) | 
`protected inline virtual `[`JsonObject`](#class_light_json_1_1_json_object)` `[`ConstructAdditionalHeaders`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logger_1a8e9e05584c49e7ce085e26c33c269145)`()` | 
`protected abstract `[`JsonObject`](#class_light_json_1_1_json_object)` `[`ConstructColumnMapping`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logger_1af43a9c04992c29f14686307c803c00fe)`()` | 
`protected abstract `[`JsonObject`](#class_light_json_1_1_json_object)` `[`ConstructValueMapping`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logger_1ad4af09334bc0c1ca6d2af991a33083bd)`()` | 
`protected inline void `[`PushLine`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logger_1a450f8ca3d659f68fdb2d7b1ac07ec630)`(params IConvertible[] strings)` | Push a line to the logger. Open the logger if it's null.
`protected inline void `[`PushString`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logger_1a7de8cce7b2ce75b9aaf49bf10ed2f6ac)`(string str)` | Push a string to the logger. Open the logger if it's null.

## Members

#### `public inline  `[`Logger`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logger_1a4d113b8316468ca318a5678bfcd46088)`(string applicationName,string applicationVersion,string userName,int sessionNumber,int[] fileIndices,bool pushToServer,string delimiter)` 

#### `public inline void `[`CloseFile`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logger_1ad80e25518f6a0ba4af943695cfed4d95)`()` 

#### `public inline void `[`CloseFile`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logger_1aab02ab9100c828f71835b2499bb36d29)`(string userName,string organization,string study,string apiKey)` 

#### `protected string `[`delimiter`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logger_1a3004e4c89ccf17420c790e9401a3bb6e) 

#### `protected inline virtual `[`JsonObject`](#class_light_json_1_1_json_object)` `[`ConstructAdditionalHeaders`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logger_1a8e9e05584c49e7ce085e26c33c269145)`()` 

#### `protected abstract `[`JsonObject`](#class_light_json_1_1_json_object)` `[`ConstructColumnMapping`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logger_1af43a9c04992c29f14686307c803c00fe)`()` 

#### `protected abstract `[`JsonObject`](#class_light_json_1_1_json_object)` `[`ConstructValueMapping`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logger_1ad4af09334bc0c1ca6d2af991a33083bd)`()` 

#### `protected inline void `[`PushLine`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logger_1a450f8ca3d659f68fdb2d7b1ac07ec630)`(params IConvertible[] strings)` 

Push a line to the logger. Open the logger if it's null.

#### `protected inline void `[`PushString`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logger_1a7de8cce7b2ce75b9aaf49bf10ed2f6ac)`(string str)` 

Push a string to the logger. Open the logger if it's null.

# class `BGC::IO::Logging::LoggingKeys` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public const string `[`GameName`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logging_keys_1a69374d0e2d29ccf48ba81bc28ee81283) | 
`public const string `[`Version`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logging_keys_1a6ef397c5e00c48aa31a397609d1df1ab) | 
`public const string `[`UserName`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logging_keys_1ac62f951e5a416c4eebd73c16d40f120e) | 
`public const string `[`Session`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logging_keys_1ae4c17b5ec70fe61b1bb950d4023e3c69) | 
`public const string `[`DeviceID`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logging_keys_1ab1221d95cb58100efdeaf17babafa64f) | 
`public const string `[`Delimiter`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logging_keys_1af1d02211120bc7c236f077eba6959741) | 
`public const string `[`DefaultColumn`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logging_keys_1a920d7439a33781b7a9df116daab05710) | 
`public const string `[`ValueMapping`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logging_keys_1aeb0f7b104b5725799dbb5514ac321227) | 
`public const string `[`ColumnMapping`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logging_keys_1aa57688bd92f4da5f46c1335ee06f4dfe) | 
`public const string `[`AdditionalHeaders`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logging_keys_1a958f8078c50a6a744de1ab60e25fe536) | 

## Members

#### `public const string `[`GameName`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logging_keys_1a69374d0e2d29ccf48ba81bc28ee81283) 

#### `public const string `[`Version`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logging_keys_1a6ef397c5e00c48aa31a397609d1df1ab) 

#### `public const string `[`UserName`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logging_keys_1ac62f951e5a416c4eebd73c16d40f120e) 

#### `public const string `[`Session`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logging_keys_1ae4c17b5ec70fe61b1bb950d4023e3c69) 

#### `public const string `[`DeviceID`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logging_keys_1ab1221d95cb58100efdeaf17babafa64f) 

#### `public const string `[`Delimiter`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logging_keys_1af1d02211120bc7c236f077eba6959741) 

#### `public const string `[`DefaultColumn`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logging_keys_1a920d7439a33781b7a9df116daab05710) 

#### `public const string `[`ValueMapping`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logging_keys_1aeb0f7b104b5725799dbb5514ac321227) 

#### `public const string `[`ColumnMapping`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logging_keys_1aa57688bd92f4da5f46c1335ee06f4dfe) 

#### `public const string `[`AdditionalHeaders`](#class_b_g_c_1_1_i_o_1_1_logging_1_1_logging_keys_1a958f8078c50a6a744de1ab60e25fe536) 

# namespace `BGC::MonoUtility` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`BGC::MonoUtility::DestroyOnDestroy`](#class_b_g_c_1_1_mono_utility_1_1_destroy_on_destroy) | 
`class `[`BGC::MonoUtility::StatusPanel`](#class_b_g_c_1_1_mono_utility_1_1_status_panel) | Used for server related tasks so we can inform the user on what is hapening

# class `BGC::MonoUtility::DestroyOnDestroy` 

```
class BGC::MonoUtility::DestroyOnDestroy
  : public MonoBehaviour
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::MonoUtility::StatusPanel` 

```
class BGC::MonoUtility::StatusPanel
  : public MonoBehaviour
```  

Used for server related tasks so we can inform the user on what is hapening

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# namespace `BGC::StateMachine` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`BGC::StateMachine::BoolCondition`](#class_b_g_c_1_1_state_machine_1_1_bool_condition) | 
`class `[`BGC::StateMachine::OrConjunction`](#class_b_g_c_1_1_state_machine_1_1_or_conjunction) | 
`class `[`BGC::StateMachine::State`](#class_b_g_c_1_1_state_machine_1_1_state) | 
`class `[`BGC::StateMachine::StateData`](#class_b_g_c_1_1_state_machine_1_1_state_data) | 
`class `[`BGC::StateMachine::StateMachine`](#class_b_g_c_1_1_state_machine_1_1_state_machine) | 
`class `[`BGC::StateMachine::Transition`](#class_b_g_c_1_1_state_machine_1_1_transition) | 
`class `[`BGC::StateMachine::TransitionCondition`](#class_b_g_c_1_1_state_machine_1_1_transition_condition) | 
`class `[`BGC::StateMachine::TriggerCondition`](#class_b_g_c_1_1_state_machine_1_1_trigger_condition) | 

# class `BGC::StateMachine::BoolCondition` 

```
class BGC::StateMachine::BoolCondition
  : public BGC.StateMachine.TransitionCondition
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`BoolCondition`](#class_b_g_c_1_1_state_machine_1_1_bool_condition_1ac9b103ac3bd635745ae3a674b32f268d)`(string key,bool val)` | 
`public inline virtual override void `[`OnTransition`](#class_b_g_c_1_1_state_machine_1_1_bool_condition_1aabbe1d85683dd74f735a48c720030d3b)`()` | Called before the transition for anything useful to be done such as consumeing triggers
`public inline virtual override bool `[`ShouldTransition`](#class_b_g_c_1_1_state_machine_1_1_bool_condition_1ae9d7880c9ea0024a5d16a5eed6f7254c)`()` | 
`protected inline virtual override void `[`StateMachineFunctionsSet`](#class_b_g_c_1_1_state_machine_1_1_bool_condition_1ada4dbae7e35c76e544e6012f0c5c0598)`()` | 

## Members

#### `public inline  `[`BoolCondition`](#class_b_g_c_1_1_state_machine_1_1_bool_condition_1ac9b103ac3bd635745ae3a674b32f268d)`(string key,bool val)` 

#### `public inline virtual override void `[`OnTransition`](#class_b_g_c_1_1_state_machine_1_1_bool_condition_1aabbe1d85683dd74f735a48c720030d3b)`()` 

Called before the transition for anything useful to be done such as consumeing triggers

#### `public inline virtual override bool `[`ShouldTransition`](#class_b_g_c_1_1_state_machine_1_1_bool_condition_1ae9d7880c9ea0024a5d16a5eed6f7254c)`()` 

#### `protected inline virtual override void `[`StateMachineFunctionsSet`](#class_b_g_c_1_1_state_machine_1_1_bool_condition_1ada4dbae7e35c76e544e6012f0c5c0598)`()` 

# class `BGC::StateMachine::OrConjunction` 

```
class BGC::StateMachine::OrConjunction
  : public BGC.StateMachine.TransitionCondition
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`OrConjunction`](#class_b_g_c_1_1_state_machine_1_1_or_conjunction_1a55f3dda9b9e7d4f16ec3964736dd6b73)`(params `[`TransitionCondition`](#class_b_g_c_1_1_state_machine_1_1_transition_condition)` conditions)` | 
`public inline virtual override void `[`OnTransition`](#class_b_g_c_1_1_state_machine_1_1_or_conjunction_1a2418ab15bbf29dd550f3e7e4c64cd21a)`()` | Called before the transition for anything useful to be done such as consumeing triggers
`public inline virtual override bool `[`ShouldTransition`](#class_b_g_c_1_1_state_machine_1_1_or_conjunction_1a0d4c67be8689c1875016143040fef406)`()` | 
`protected inline virtual override void `[`StateMachineFunctionsSet`](#class_b_g_c_1_1_state_machine_1_1_or_conjunction_1aa42f250e84439d873e5cb9df2cbec34a)`()` | 

## Members

#### `public inline  `[`OrConjunction`](#class_b_g_c_1_1_state_machine_1_1_or_conjunction_1a55f3dda9b9e7d4f16ec3964736dd6b73)`(params `[`TransitionCondition`](#class_b_g_c_1_1_state_machine_1_1_transition_condition)` conditions)` 

#### `public inline virtual override void `[`OnTransition`](#class_b_g_c_1_1_state_machine_1_1_or_conjunction_1a2418ab15bbf29dd550f3e7e4c64cd21a)`()` 

Called before the transition for anything useful to be done such as consumeing triggers

#### `public inline virtual override bool `[`ShouldTransition`](#class_b_g_c_1_1_state_machine_1_1_or_conjunction_1a0d4c67be8689c1875016143040fef406)`()` 

#### `protected inline virtual override void `[`StateMachineFunctionsSet`](#class_b_g_c_1_1_state_machine_1_1_or_conjunction_1aa42f250e84439d873e5cb9df2cbec34a)`()` 

# class `BGC::StateMachine::State` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`State`](#class_b_g_c_1_1_state_machine_1_1_state_1aac79cb41d306107ecb20236d87346c9d)`()` | Create a state with the default name
`public inline  `[`State`](#class_b_g_c_1_1_state_machine_1_1_state_1a3968e8d3bb105b623d149520c89013aa)`(string name)` | Create a state with a custom name rather than the default
`public abstract void `[`OnEnter`](#class_b_g_c_1_1_state_machine_1_1_state_1ae9484aef9ad0e98f808d0611d5efb822)`()` | Called when the state is entered
`public abstract void `[`OnExit`](#class_b_g_c_1_1_state_machine_1_1_state_1a27cda4926fa376cd6fea7fcddce910eb)`()` | Called when the state is exited before the next state is entered
`public inline void `[`SetStateMachineFunctions`](#class_b_g_c_1_1_state_machine_1_1_state_1a0b043816bfb0bf2e87f1c2af98068035)`(Action< string > activateTrigger,Func< string, bool > getTrigger,Func< string, bool > getBool,Action< string, bool > setBool)` | Receive state machine related functions that give states required behaviour
`public inline void `[`SetVerbose`](#class_b_g_c_1_1_state_machine_1_1_state_1a4f5b40c742a48f1d6c5cfe220eaafc4f)`(bool isVerbose)` | Set whether the state machine is verbose or not
`protected inline void `[`ActivateTrigger`](#class_b_g_c_1_1_state_machine_1_1_state_1a1bcbb446bb0d8fa79782eee0ce945b2c)`(string key)` | Activate a trigger in the state machine this state is apart of
`protected inline void `[`SetBool`](#class_b_g_c_1_1_state_machine_1_1_state_1a695a9a88ce2556d4c863deda8900dc2c)`(string key,bool val)` | Set a bool in the state machine this state is apart of
`protected inline bool `[`GetBool`](#class_b_g_c_1_1_state_machine_1_1_state_1a86752b1030b653aff6f061ec6941e458)`(string key)` | Get a bool from the state machine this state is apart of
`protected inline bool `[`GetTrigger`](#class_b_g_c_1_1_state_machine_1_1_state_1ae62dc5efd657a640e371b22506ea6d11)`(string key)` | Get a trigger from the state machine this state is apart of
`protected inline void `[`LogOnEnter`](#class_b_g_c_1_1_state_machine_1_1_state_1a95aba1dfe715ddb801dcc8aac13595e2)`()` | Call when a function a state has been entered
`protected inline void `[`LogOnExit`](#class_b_g_c_1_1_state_machine_1_1_state_1af9a2c7390f448c936bb7210d60f6a436)`()` | Call when a statre has ben exit

## Members

#### `public inline  `[`State`](#class_b_g_c_1_1_state_machine_1_1_state_1aac79cb41d306107ecb20236d87346c9d)`()` 

Create a state with the default name

#### `public inline  `[`State`](#class_b_g_c_1_1_state_machine_1_1_state_1a3968e8d3bb105b623d149520c89013aa)`(string name)` 

Create a state with a custom name rather than the default

#### Parameters
* `name`

#### `public abstract void `[`OnEnter`](#class_b_g_c_1_1_state_machine_1_1_state_1ae9484aef9ad0e98f808d0611d5efb822)`()` 

Called when the state is entered

#### `public abstract void `[`OnExit`](#class_b_g_c_1_1_state_machine_1_1_state_1a27cda4926fa376cd6fea7fcddce910eb)`()` 

Called when the state is exited before the next state is entered

#### `public inline void `[`SetStateMachineFunctions`](#class_b_g_c_1_1_state_machine_1_1_state_1a0b043816bfb0bf2e87f1c2af98068035)`(Action< string > activateTrigger,Func< string, bool > getTrigger,Func< string, bool > getBool,Action< string, bool > setBool)` 

Receive state machine related functions that give states required behaviour

#### Parameters
* `activateTrigger` 
* `getTrigger` 
* `getBool` 
* `setBool`

#### `public inline void `[`SetVerbose`](#class_b_g_c_1_1_state_machine_1_1_state_1a4f5b40c742a48f1d6c5cfe220eaafc4f)`(bool isVerbose)` 

Set whether the state machine is verbose or not

#### Parameters
* `isVerbose`

#### `protected inline void `[`ActivateTrigger`](#class_b_g_c_1_1_state_machine_1_1_state_1a1bcbb446bb0d8fa79782eee0ce945b2c)`(string key)` 

Activate a trigger in the state machine this state is apart of

#### Parameters
* `key` 

#### Returns

#### `protected inline void `[`SetBool`](#class_b_g_c_1_1_state_machine_1_1_state_1a695a9a88ce2556d4c863deda8900dc2c)`(string key,bool val)` 

Set a bool in the state machine this state is apart of

#### Parameters
* `key` 
* `val` 

#### Returns

#### `protected inline bool `[`GetBool`](#class_b_g_c_1_1_state_machine_1_1_state_1a86752b1030b653aff6f061ec6941e458)`(string key)` 

Get a bool from the state machine this state is apart of

#### Parameters
* `key` 

#### Returns

#### `protected inline bool `[`GetTrigger`](#class_b_g_c_1_1_state_machine_1_1_state_1ae62dc5efd657a640e371b22506ea6d11)`(string key)` 

Get a trigger from the state machine this state is apart of

#### Parameters
* `key` 

#### Returns

#### `protected inline void `[`LogOnEnter`](#class_b_g_c_1_1_state_machine_1_1_state_1a95aba1dfe715ddb801dcc8aac13595e2)`()` 

Call when a function a state has been entered

#### `protected inline void `[`LogOnExit`](#class_b_g_c_1_1_state_machine_1_1_state_1af9a2c7390f448c936bb7210d60f6a436)`()` 

Call when a statre has ben exit

# class `BGC::StateMachine::StateData` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline void `[`AddBoolean`](#class_b_g_c_1_1_state_machine_1_1_state_data_1ad4708446204a3b732ade23807646b60a)`(string key,bool value)` | 
`public inline void `[`SetBoolean`](#class_b_g_c_1_1_state_machine_1_1_state_data_1a643698fc14aa6fcf9bd5335a51b61577)`(string key,bool value)` | 
`public inline bool `[`GetBoolean`](#class_b_g_c_1_1_state_machine_1_1_state_data_1aa9ef39c757dbc71ba2ddd7cfd4ccbbbb)`(string key)` | 
`public inline void `[`AddTrigger`](#class_b_g_c_1_1_state_machine_1_1_state_data_1af2242d239387eede456f7f8a2a4d5ecc)`(string key)` | 
`public inline void `[`ActivateTrigger`](#class_b_g_c_1_1_state_machine_1_1_state_data_1a7652b8cc8ea3faa4791a81646329e7cd)`(string key)` | 
`public inline void `[`DeActivateTrigger`](#class_b_g_c_1_1_state_machine_1_1_state_data_1a7e5ef8cff9aa07c3a225fe33334f917a)`(string key)` | 
`public inline bool `[`GetTrigger`](#class_b_g_c_1_1_state_machine_1_1_state_data_1aa0d564ec22818bd413aaa51373411da2)`(string key)` | 

## Members

#### `public inline void `[`AddBoolean`](#class_b_g_c_1_1_state_machine_1_1_state_data_1ad4708446204a3b732ade23807646b60a)`(string key,bool value)` 

#### `public inline void `[`SetBoolean`](#class_b_g_c_1_1_state_machine_1_1_state_data_1a643698fc14aa6fcf9bd5335a51b61577)`(string key,bool value)` 

#### `public inline bool `[`GetBoolean`](#class_b_g_c_1_1_state_machine_1_1_state_data_1aa9ef39c757dbc71ba2ddd7cfd4ccbbbb)`(string key)` 

#### `public inline void `[`AddTrigger`](#class_b_g_c_1_1_state_machine_1_1_state_data_1af2242d239387eede456f7f8a2a4d5ecc)`(string key)` 

#### `public inline void `[`ActivateTrigger`](#class_b_g_c_1_1_state_machine_1_1_state_data_1a7652b8cc8ea3faa4791a81646329e7cd)`(string key)` 

#### `public inline void `[`DeActivateTrigger`](#class_b_g_c_1_1_state_machine_1_1_state_data_1a7e5ef8cff9aa07c3a225fe33334f917a)`(string key)` 

#### `public inline bool `[`GetTrigger`](#class_b_g_c_1_1_state_machine_1_1_state_data_1aa0d564ec22818bd413aaa51373411da2)`(string key)` 

# class `BGC::StateMachine::StateMachine` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`StateMachine`](#class_b_g_c_1_1_state_machine_1_1_state_machine_1acd5a102420474c40f18c5982e7cb10c9)`(bool verbose)` | 
`public inline void `[`AddState`](#class_b_g_c_1_1_state_machine_1_1_state_machine_1af5189c13d0827ef16bdf96b87960e9b7)`(`[`State`](#class_b_g_c_1_1_state_machine_1_1_state)` state)` | Add a state to the state machine
`public inline void `[`AddEntryState`](#class_b_g_c_1_1_state_machine_1_1_state_machine_1a5a6548021fdf867fca8d8c94eda54f9b)`(`[`State`](#class_b_g_c_1_1_state_machine_1_1_state)` state)` | Add the state to where the game runs
`public inline void `[`AddTransition`](#class_b_g_c_1_1_state_machine_1_1_state_machine_1a8f682e55fc245cd73cd4608e7500fe56)`(`[`State`](#class_b_g_c_1_1_state_machine_1_1_state)` fromState,`[`State`](#class_b_g_c_1_1_state_machine_1_1_state)` targetState,params `[`TransitionCondition`](#class_b_g_c_1_1_state_machine_1_1_transition_condition)` conditions)` | Add a transition to a state
`public inline void `[`AddAnyStateTransition`](#class_b_g_c_1_1_state_machine_1_1_state_machine_1a9f43be3a028c05eba4da4ee0e61d6a77)`(`[`State`](#class_b_g_c_1_1_state_machine_1_1_state)` targetState,params `[`TransitionCondition`](#class_b_g_c_1_1_state_machine_1_1_transition_condition)` conditions)` | Add a transition that can occur on any state
`public inline void `[`AddBool`](#class_b_g_c_1_1_state_machine_1_1_state_machine_1a82144d6f5febce5ceb254e5d4875a1aa)`(string key,bool value)` | Add a boolean that can affect transitions
`public inline bool `[`GetBool`](#class_b_g_c_1_1_state_machine_1_1_state_machine_1ab3066c107b1d76766bbe3b3261c3633b)`(string key)` | Get a boolean that can affect transitions Warning: Should only be called from State!
`public inline void `[`AddTrigger`](#class_b_g_c_1_1_state_machine_1_1_state_machine_1a62d877fe58e56a4d84d879ef963651d5)`(string key)` | Add a trigger that can cause the state machine to go to the next state
`public inline void `[`ActivateTrigger`](#class_b_g_c_1_1_state_machine_1_1_state_machine_1a11cd0d584990dd68366efa2b2c81dab5)`(string key)` | Activate a trigger to move the state machine forward Warning: Should only be called from State!
`public inline void `[`SetBool`](#class_b_g_c_1_1_state_machine_1_1_state_machine_1ae663313520e35e48ec8ff31b2edbcc70)`(string key,bool value)` | Set a boolean that can affect transitions Warning: Should only be called from State!
`public inline bool `[`GetTrigger`](#class_b_g_c_1_1_state_machine_1_1_state_machine_1aa214c95ea99c548249f249947a70c4af)`(string key)` | Gets a trigger value Warning: Should only be called from State!
`public inline void `[`Start`](#class_b_g_c_1_1_state_machine_1_1_state_machine_1a5b15896d147bb2dfd3b6c170791c6f92)`()` | Run the first state of the state machine
`public inline void `[`Reset`](#class_b_g_c_1_1_state_machine_1_1_state_machine_1a0d6f2fedbcef4346f8288c36ec413a79)`()` | 
`public inline string `[`CurrentState`](#class_b_g_c_1_1_state_machine_1_1_state_machine_1a38811aa54dd818d4ed0413d5df767844)`()` | 

## Members

#### `public inline  `[`StateMachine`](#class_b_g_c_1_1_state_machine_1_1_state_machine_1acd5a102420474c40f18c5982e7cb10c9)`(bool verbose)` 

#### `public inline void `[`AddState`](#class_b_g_c_1_1_state_machine_1_1_state_machine_1af5189c13d0827ef16bdf96b87960e9b7)`(`[`State`](#class_b_g_c_1_1_state_machine_1_1_state)` state)` 

Add a state to the state machine

#### Parameters
* `state` 

#### Returns
True if the state was added

#### `public inline void `[`AddEntryState`](#class_b_g_c_1_1_state_machine_1_1_state_machine_1a5a6548021fdf867fca8d8c94eda54f9b)`(`[`State`](#class_b_g_c_1_1_state_machine_1_1_state)` state)` 

Add the state to where the game runs

#### Parameters
* `state` 

#### Returns

#### `public inline void `[`AddTransition`](#class_b_g_c_1_1_state_machine_1_1_state_machine_1a8f682e55fc245cd73cd4608e7500fe56)`(`[`State`](#class_b_g_c_1_1_state_machine_1_1_state)` fromState,`[`State`](#class_b_g_c_1_1_state_machine_1_1_state)` targetState,params `[`TransitionCondition`](#class_b_g_c_1_1_state_machine_1_1_transition_condition)` conditions)` 

Add a transition to a state

#### Parameters
* `transition`

#### `public inline void `[`AddAnyStateTransition`](#class_b_g_c_1_1_state_machine_1_1_state_machine_1a9f43be3a028c05eba4da4ee0e61d6a77)`(`[`State`](#class_b_g_c_1_1_state_machine_1_1_state)` targetState,params `[`TransitionCondition`](#class_b_g_c_1_1_state_machine_1_1_transition_condition)` conditions)` 

Add a transition that can occur on any state

#### Parameters
* `transition`

#### `public inline void `[`AddBool`](#class_b_g_c_1_1_state_machine_1_1_state_machine_1a82144d6f5febce5ceb254e5d4875a1aa)`(string key,bool value)` 

Add a boolean that can affect transitions

#### Parameters
* `key` 
* `value` 

#### Returns
True if the boolean was added without error

#### `public inline bool `[`GetBool`](#class_b_g_c_1_1_state_machine_1_1_state_machine_1ab3066c107b1d76766bbe3b3261c3633b)`(string key)` 

Get a boolean that can affect transitions Warning: Should only be called from State!

#### Parameters
* `key` 

#### Returns
Value of the key. False is default if value is not found.

#### `public inline void `[`AddTrigger`](#class_b_g_c_1_1_state_machine_1_1_state_machine_1a62d877fe58e56a4d84d879ef963651d5)`(string key)` 

Add a trigger that can cause the state machine to go to the next state

#### Parameters
* `key` 

#### Returns
True if the trigger was added

#### `public inline void `[`ActivateTrigger`](#class_b_g_c_1_1_state_machine_1_1_state_machine_1a11cd0d584990dd68366efa2b2c81dab5)`(string key)` 

Activate a trigger to move the state machine forward Warning: Should only be called from State!

#### Parameters
* `key` 

#### Returns
True if the trigger was succesfully activated

#### `public inline void `[`SetBool`](#class_b_g_c_1_1_state_machine_1_1_state_machine_1ae663313520e35e48ec8ff31b2edbcc70)`(string key,bool value)` 

Set a boolean that can affect transitions Warning: Should only be called from State!

#### Parameters
* `key` 
* `value` 

#### Returns
True if the boolean was set without error

#### `public inline bool `[`GetTrigger`](#class_b_g_c_1_1_state_machine_1_1_state_machine_1aa214c95ea99c548249f249947a70c4af)`(string key)` 

Gets a trigger value Warning: Should only be called from State!

#### Parameters
* `key` 

#### Returns

#### `public inline void `[`Start`](#class_b_g_c_1_1_state_machine_1_1_state_machine_1a5b15896d147bb2dfd3b6c170791c6f92)`()` 

Run the first state of the state machine

#### Returns
True if the state machine started

#### `public inline void `[`Reset`](#class_b_g_c_1_1_state_machine_1_1_state_machine_1a0d6f2fedbcef4346f8288c36ec413a79)`()` 

#### `public inline string `[`CurrentState`](#class_b_g_c_1_1_state_machine_1_1_state_machine_1a38811aa54dd818d4ed0413d5df767844)`()` 

# class `BGC::StateMachine::Transition` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public string `[`TargetState`](#class_b_g_c_1_1_state_machine_1_1_transition_1a1390d8968f0538cbe5f6da719ba1404e) | Get name of the state this transition goes to
`public inline  `[`Transition`](#class_b_g_c_1_1_state_machine_1_1_transition_1af3ec400a99982c4bca05df8e5f59e4f3)`(`[`State`](#class_b_g_c_1_1_state_machine_1_1_state)` targetState,params `[`TransitionCondition`](#class_b_g_c_1_1_state_machine_1_1_transition_condition)` transitionConditions)` | Construct abstract transtion to define path
`public inline void `[`SetStateDataRetrievers`](#class_b_g_c_1_1_state_machine_1_1_transition_1ac5aea9a3b8b433a4bbd411b8b41d73f6)`(Func< string, bool > getBool,Func< string, bool > getTrigger,Action< string > consumeTrigger)` | Add state machine data which is required for checking info
`public inline bool `[`ShouldTransition`](#class_b_g_c_1_1_state_machine_1_1_transition_1a5a59c13a67a467dee53546f485cae1d5)`()` | Test whether or not this transition should occur
`public inline void `[`OnTransition`](#class_b_g_c_1_1_state_machine_1_1_transition_1a189cc99440837db4c89285ce4873e2cc)`()` | Right before a transition this function is called so the transition and clean anything it has done up. For example: deactivating any triggers it has used is required
`protected Func< string, bool > `[`GetBool`](#class_b_g_c_1_1_state_machine_1_1_transition_1a5e050dbf7cbf78240b047a3ad05736c5) | 
`protected Func< string, bool > `[`GetTrigger`](#class_b_g_c_1_1_state_machine_1_1_transition_1a512f483c13f5da868dcb970f2bd31b73) | 
`protected Action< string > `[`ConsumeTrigger`](#class_b_g_c_1_1_state_machine_1_1_transition_1af56bb43f89dd658bdb1a1ff47c0f07d5) | 

## Members

#### `public string `[`TargetState`](#class_b_g_c_1_1_state_machine_1_1_transition_1a1390d8968f0538cbe5f6da719ba1404e) 

Get name of the state this transition goes to

#### `public inline  `[`Transition`](#class_b_g_c_1_1_state_machine_1_1_transition_1af3ec400a99982c4bca05df8e5f59e4f3)`(`[`State`](#class_b_g_c_1_1_state_machine_1_1_state)` targetState,params `[`TransitionCondition`](#class_b_g_c_1_1_state_machine_1_1_transition_condition)` transitionConditions)` 

Construct abstract transtion to define path

#### Parameters
* `fromState` 
* `targetState`

#### `public inline void `[`SetStateDataRetrievers`](#class_b_g_c_1_1_state_machine_1_1_transition_1ac5aea9a3b8b433a4bbd411b8b41d73f6)`(Func< string, bool > getBool,Func< string, bool > getTrigger,Action< string > consumeTrigger)` 

Add state machine data which is required for checking info

#### Parameters
* `stateData`

#### `public inline bool `[`ShouldTransition`](#class_b_g_c_1_1_state_machine_1_1_transition_1a5a59c13a67a467dee53546f485cae1d5)`()` 

Test whether or not this transition should occur

#### Returns
True if a transition should occur

#### `public inline void `[`OnTransition`](#class_b_g_c_1_1_state_machine_1_1_transition_1a189cc99440837db4c89285ce4873e2cc)`()` 

Right before a transition this function is called so the transition and clean anything it has done up. For example: deactivating any triggers it has used is required

#### `protected Func< string, bool > `[`GetBool`](#class_b_g_c_1_1_state_machine_1_1_transition_1a5e050dbf7cbf78240b047a3ad05736c5) 

#### `protected Func< string, bool > `[`GetTrigger`](#class_b_g_c_1_1_state_machine_1_1_transition_1a512f483c13f5da868dcb970f2bd31b73) 

#### `protected Action< string > `[`ConsumeTrigger`](#class_b_g_c_1_1_state_machine_1_1_transition_1af56bb43f89dd658bdb1a1ff47c0f07d5) 

# class `BGC::StateMachine::TransitionCondition` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline void `[`SetStateMachineFunctions`](#class_b_g_c_1_1_state_machine_1_1_transition_condition_1a825c0bc4fa638215dc05305a9592c17c)`(Func< string, bool > getBool,Func< string, bool > getTrigger,Action< string > consumeTrigger)` | 
`public abstract void `[`OnTransition`](#class_b_g_c_1_1_state_machine_1_1_transition_condition_1a251a119a54ded01b4c811c45dc902455)`()` | Called before the transition for anything useful to be done such as consumeing triggers
`public abstract bool `[`ShouldTransition`](#class_b_g_c_1_1_state_machine_1_1_transition_condition_1a28d05ff6ef4dcd989ffe787fbd59310f)`()` | 
`protected Func< string, bool > `[`getBool`](#class_b_g_c_1_1_state_machine_1_1_transition_condition_1ace672c30d04d21d2234a5070c9e1ef75) | 
`protected Func< string, bool > `[`getTrigger`](#class_b_g_c_1_1_state_machine_1_1_transition_condition_1aa82b0249b1dec6c61f15a4530adc13d6) | 
`protected Action< string > `[`consumeTrigger`](#class_b_g_c_1_1_state_machine_1_1_transition_condition_1af0bbe91e58863ddb92caf53873e37882) | 
`protected abstract void `[`StateMachineFunctionsSet`](#class_b_g_c_1_1_state_machine_1_1_transition_condition_1a9d35b0da6310ca9a3077921b5e7f7609)`()` | 

## Members

#### `public inline void `[`SetStateMachineFunctions`](#class_b_g_c_1_1_state_machine_1_1_transition_condition_1a825c0bc4fa638215dc05305a9592c17c)`(Func< string, bool > getBool,Func< string, bool > getTrigger,Action< string > consumeTrigger)` 

#### `public abstract void `[`OnTransition`](#class_b_g_c_1_1_state_machine_1_1_transition_condition_1a251a119a54ded01b4c811c45dc902455)`()` 

Called before the transition for anything useful to be done such as consumeing triggers

#### `public abstract bool `[`ShouldTransition`](#class_b_g_c_1_1_state_machine_1_1_transition_condition_1a28d05ff6ef4dcd989ffe787fbd59310f)`()` 

#### `protected Func< string, bool > `[`getBool`](#class_b_g_c_1_1_state_machine_1_1_transition_condition_1ace672c30d04d21d2234a5070c9e1ef75) 

#### `protected Func< string, bool > `[`getTrigger`](#class_b_g_c_1_1_state_machine_1_1_transition_condition_1aa82b0249b1dec6c61f15a4530adc13d6) 

#### `protected Action< string > `[`consumeTrigger`](#class_b_g_c_1_1_state_machine_1_1_transition_condition_1af0bbe91e58863ddb92caf53873e37882) 

#### `protected abstract void `[`StateMachineFunctionsSet`](#class_b_g_c_1_1_state_machine_1_1_transition_condition_1a9d35b0da6310ca9a3077921b5e7f7609)`()` 

# class `BGC::StateMachine::TriggerCondition` 

```
class BGC::StateMachine::TriggerCondition
  : public BGC.StateMachine.TransitionCondition
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`TriggerCondition`](#class_b_g_c_1_1_state_machine_1_1_trigger_condition_1a4a4fdafedf25e67b7ac42596b9bd7698)`(string key)` | 
`public inline virtual override void `[`OnTransition`](#class_b_g_c_1_1_state_machine_1_1_trigger_condition_1a0e2d72d3ac5b9acf12bfa739c0e1f4c8)`()` | Called before the transition for anything useful to be done such as consumeing triggers
`public inline virtual override bool `[`ShouldTransition`](#class_b_g_c_1_1_state_machine_1_1_trigger_condition_1a1e1bbe5c6cc085603b04ca73e3ed3e98)`()` | 
`protected inline virtual override void `[`StateMachineFunctionsSet`](#class_b_g_c_1_1_state_machine_1_1_trigger_condition_1a8f7611041adeb3200ef04e2a8de1566c)`()` | 

## Members

#### `public inline  `[`TriggerCondition`](#class_b_g_c_1_1_state_machine_1_1_trigger_condition_1a4a4fdafedf25e67b7ac42596b9bd7698)`(string key)` 

#### `public inline virtual override void `[`OnTransition`](#class_b_g_c_1_1_state_machine_1_1_trigger_condition_1a0e2d72d3ac5b9acf12bfa739c0e1f4c8)`()` 

Called before the transition for anything useful to be done such as consumeing triggers

#### `public inline virtual override bool `[`ShouldTransition`](#class_b_g_c_1_1_state_machine_1_1_trigger_condition_1a1e1bbe5c6cc085603b04ca73e3ed3e98)`()` 

#### `protected inline virtual override void `[`StateMachineFunctionsSet`](#class_b_g_c_1_1_state_machine_1_1_trigger_condition_1a8f7611041adeb3200ef04e2a8de1566c)`()` 

# namespace `BGC::Tests` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`BGC::Tests::BagTests`](#class_b_g_c_1_1_tests_1_1_bag_tests) | 
`class `[`BGC::Tests::RandomValueTests`](#class_b_g_c_1_1_tests_1_1_random_value_tests) | 

# class `BGC::Tests::BagTests` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline void `[`PsEmptyTests`](#class_b_g_c_1_1_tests_1_1_bag_tests_1a8393262a2f9468b116c0cb68e6061fcc)`()` | 
`public inline void `[`PullTests`](#class_b_g_c_1_1_tests_1_1_bag_tests_1af267820d6d127b01b4967fdb9858501c)`()` | 
`public inline void `[`PullAutoResetTests`](#class_b_g_c_1_1_tests_1_1_bag_tests_1a4c1858b594e0d17fc517fb41ce3783b8)`()` | 

## Members

#### `public inline void `[`PsEmptyTests`](#class_b_g_c_1_1_tests_1_1_bag_tests_1a8393262a2f9468b116c0cb68e6061fcc)`()` 

#### `public inline void `[`PullTests`](#class_b_g_c_1_1_tests_1_1_bag_tests_1af267820d6d127b01b4967fdb9858501c)`()` 

#### `public inline void `[`PullAutoResetTests`](#class_b_g_c_1_1_tests_1_1_bag_tests_1a4c1858b594e0d17fc517fb41ce3783b8)`()` 

# class `BGC::Tests::RandomValueTests` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline void `[`RVTestMaxIndicies`](#class_b_g_c_1_1_tests_1_1_random_value_tests_1a59fceb2c4f784d26349fde9d76a2ca95)`()` | 
`public inline void `[`RVTestOutOfRangeIndicies`](#class_b_g_c_1_1_tests_1_1_random_value_tests_1a814d467548336bfe5f0aa4cddf081a38)`()` | 
`public inline void `[`RVTestAllButOneIndicies`](#class_b_g_c_1_1_tests_1_1_random_value_tests_1a3711a889e64fadb7dd6681329ec9ce84)`()` | 
`public inline void `[`RVTestNoIndicies`](#class_b_g_c_1_1_tests_1_1_random_value_tests_1a45d38d605b320e09e53d9db8c9310ff2)`()` | 
`public inline void `[`RVTestEmptyList`](#class_b_g_c_1_1_tests_1_1_random_value_tests_1a4d958becea197e10d42bbb10404187e7)`()` | 

## Members

#### `public inline void `[`RVTestMaxIndicies`](#class_b_g_c_1_1_tests_1_1_random_value_tests_1a59fceb2c4f784d26349fde9d76a2ca95)`()` 

#### `public inline void `[`RVTestOutOfRangeIndicies`](#class_b_g_c_1_1_tests_1_1_random_value_tests_1a814d467548336bfe5f0aa4cddf081a38)`()` 

#### `public inline void `[`RVTestAllButOneIndicies`](#class_b_g_c_1_1_tests_1_1_random_value_tests_1a3711a889e64fadb7dd6681329ec9ce84)`()` 

#### `public inline void `[`RVTestNoIndicies`](#class_b_g_c_1_1_tests_1_1_random_value_tests_1a45d38d605b320e09e53d9db8c9310ff2)`()` 

#### `public inline void `[`RVTestEmptyList`](#class_b_g_c_1_1_tests_1_1_random_value_tests_1a4d958becea197e10d42bbb10404187e7)`()` 

# namespace `BGC::UI` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`BGC::UI::ColorUIExtensions`](#class_b_g_c_1_1_u_i_1_1_color_u_i_extensions) | 
`class `[`BGC::UI::GraphicExtensions`](#class_b_g_c_1_1_u_i_1_1_graphic_extensions) | Set of extensions to image that allow for easy modification of the image's color.
`class `[`BGC::UI::ImageExtensions`](#class_b_g_c_1_1_u_i_1_1_image_extensions) | Set of extensions to image that allow for easy modification of the image's color.

# class `BGC::UI::ColorUIExtensions` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::UI::GraphicExtensions` 

Set of extensions to image that allow for easy modification of the image's color.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::UI::ImageExtensions` 

Set of extensions to image that allow for easy modification of the image's color.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# namespace `BGC::Utility` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`BGC::Utility::BgcToJson`](#class_b_g_c_1_1_utility_1_1_bgc_to_json) | 
`class `[`BGC::Utility::CoroutineUtility`](#class_b_g_c_1_1_utility_1_1_coroutine_utility) | 
`class `[`BGC::Utility::EmptyMonobehaviour`](#class_b_g_c_1_1_utility_1_1_empty_monobehaviour) | 
`class `[`BGC::Utility::EnumSerialization`](#class_b_g_c_1_1_utility_1_1_enum_serialization) | 
`class `[`BGC::Utility::EnumUtility`](#class_b_g_c_1_1_utility_1_1_enum_utility) | 
`class `[`BGC::Utility::IdManager`](#class_b_g_c_1_1_utility_1_1_id_manager) | 
`class `[`BGC::Utility::JsonUtility`](#class_b_g_c_1_1_utility_1_1_json_utility) | 
`class `[`BGC::Utility::LogFilesTos3`](#class_b_g_c_1_1_utility_1_1_log_files_tos3) | 
`class `[`BGC::Utility::ReservedFiles`](#class_b_g_c_1_1_utility_1_1_reserved_files) | 
`class `[`BGC::Utility::ResourceUtility`](#class_b_g_c_1_1_utility_1_1_resource_utility) | 
`class `[`BGC::Utility::StaticIdManager`](#class_b_g_c_1_1_utility_1_1_static_id_manager) | 
`class `[`BGC::Utility::StopWatch`](#class_b_g_c_1_1_utility_1_1_stop_watch) | 

# class `BGC::Utility::BgcToJson` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::Utility::CoroutineUtility` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::Utility::EmptyMonobehaviour` 

```
class BGC::Utility::EmptyMonobehaviour
  : public MonoBehaviour
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::Utility::EnumSerialization` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline bool `[`AddEnumToDic< T >`](#class_b_g_c_1_1_utility_1_1_enum_serialization_1a9165f137b9ad54ec639ad29ad92f32d8)`(T Enum)` | Adds an Enum Value to serialization
`public inline T `[`StringToEnum< T >`](#class_b_g_c_1_1_utility_1_1_enum_serialization_1a08b8b9fdeaba5fd6290487921fc5f5eb)`(string str)` | Converts a String to an Enum that was added to the serialization

## Members

#### `public inline bool `[`AddEnumToDic< T >`](#class_b_g_c_1_1_utility_1_1_enum_serialization_1a9165f137b9ad54ec639ad29ad92f32d8)`(T Enum)` 

Adds an Enum Value to serialization

#### Parameters
* `T` 

#### Parameters
* `Enum` 

#### Returns

#### `public inline T `[`StringToEnum< T >`](#class_b_g_c_1_1_utility_1_1_enum_serialization_1a08b8b9fdeaba5fd6290487921fc5f5eb)`(string str)` 

Converts a String to an Enum that was added to the serialization

#### Parameters
* `T` 

#### Parameters
* `str` 

#### Returns

# class `BGC::Utility::EnumUtility` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::Utility::IdManager` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline void `[`Reset`](#class_b_g_c_1_1_utility_1_1_id_manager_1ae2cca89ee1a3ab42345137d97b81b949)`()` | 
`public inline int `[`GetId`](#class_b_g_c_1_1_utility_1_1_id_manager_1a51226d139bad5fb40364af52a15e8cc1)`()` | 

## Members

#### `public inline void `[`Reset`](#class_b_g_c_1_1_utility_1_1_id_manager_1ae2cca89ee1a3ab42345137d97b81b949)`()` 

#### `public inline int `[`GetId`](#class_b_g_c_1_1_utility_1_1_id_manager_1a51226d139bad5fb40364af52a15e8cc1)`()` 

# class `BGC::Utility::JsonUtility` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::Utility::LogFilesTos3` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::Utility::ReservedFiles` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::Utility::ResourceUtility` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public const string `[`ResourcesDirectory`](#class_b_g_c_1_1_utility_1_1_resource_utility_1a0af6e9d77e4b2f6948e58f891b60e758) | 
`public const char `[`FileDelimiter`](#class_b_g_c_1_1_utility_1_1_resource_utility_1a6c65ea6a70fdbbe8961e0e609c3ccb78) | 
`public const char `[`Extension`](#class_b_g_c_1_1_utility_1_1_resource_utility_1aa65563bd03ccbf7a89fe247e2b26fbbc) | 

## Members

#### `public const string `[`ResourcesDirectory`](#class_b_g_c_1_1_utility_1_1_resource_utility_1a0af6e9d77e4b2f6948e58f891b60e758) 

#### `public const char `[`FileDelimiter`](#class_b_g_c_1_1_utility_1_1_resource_utility_1a6c65ea6a70fdbbe8961e0e609c3ccb78) 

#### `public const char `[`Extension`](#class_b_g_c_1_1_utility_1_1_resource_utility_1aa65563bd03ccbf7a89fe247e2b26fbbc) 

# class `BGC::Utility::StaticIdManager` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::Utility::StopWatch` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# namespace `BGC::Utility::FileBrowser` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`BGC::Utility::FileBrowser::FileBrowser`](#class_b_g_c_1_1_utility_1_1_file_browser_1_1_file_browser) | Script for scene that allows users to view files in a local project

# class `BGC::Utility::FileBrowser::FileBrowser` 

```
class BGC::Utility::FileBrowser::FileBrowser
  : public MonoBehaviour
```  

Script for scene that allows users to view files in a local project

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# namespace `BGC::Utility::Inspector` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`BGC::Utility::Inspector::ReadOnlyAttribute`](#class_b_g_c_1_1_utility_1_1_inspector_1_1_read_only_attribute) | 

# class `BGC::Utility::Inspector::ReadOnlyAttribute` 

```
class BGC::Utility::Inspector::ReadOnlyAttribute
  : public PropertyAttribute
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# namespace `BGC::Utility::Math` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`BGC::Utility::Math::ByteMath`](#class_b_g_c_1_1_utility_1_1_math_1_1_byte_math) | 
`class `[`BGC::Utility::Math::Combinatorics`](#class_b_g_c_1_1_utility_1_1_math_1_1_combinatorics) | 
`class `[`BGC::Utility::Math::Conversion`](#class_b_g_c_1_1_utility_1_1_math_1_1_conversion) | 
`class `[`BGC::Utility::Math::CustomRandom`](#class_b_g_c_1_1_utility_1_1_math_1_1_custom_random) | 
`class `[`BGC::Utility::Math::GeneralMath`](#class_b_g_c_1_1_utility_1_1_math_1_1_general_math) | 
`class `[`BGC::Utility::Math::Probability`](#class_b_g_c_1_1_utility_1_1_math_1_1_probability) | 
`class `[`BGC::Utility::Math::SetOperations`](#class_b_g_c_1_1_utility_1_1_math_1_1_set_operations) | 

# class `BGC::Utility::Math::ByteMath` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::Utility::Math::Combinatorics` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::Utility::Math::Conversion` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::Utility::Math::CustomRandom` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::Utility::Math::GeneralMath` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::Utility::Math::Probability` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::Utility::Math::SetOperations` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# namespace `BGC::Utility::Unity` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`BGC::Utility::Unity::EditorLog`](#class_b_g_c_1_1_utility_1_1_unity_1_1_editor_log) | 
`class `[`BGC::Utility::Unity::ScreenShotOnButtonPress`](#class_b_g_c_1_1_utility_1_1_unity_1_1_screen_shot_on_button_press) | 

# class `BGC::Utility::Unity::EditorLog` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::Utility::Unity::ScreenShotOnButtonPress` 

```
class BGC::Utility::Unity::ScreenShotOnButtonPress
  : public MonoBehaviour
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# namespace `BGC::Web` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`BGC::Web::AWSServer`](#class_b_g_c_1_1_web_1_1_a_w_s_server) | 

# class `BGC::Web::AWSServer` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public const string `[`ConditionURL`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1a1d000619ed8a61bf32c3b5de0465929b) | 
`public const string `[`CodeURL`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1a5822d819bd703a19e92d73954f3e983b) | 
`public const string `[`ToS3URL`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1a4109c85521401fd354cd079c4e44af7b) | 
`public const string `[`PathSeparator`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1ad4a17af2332eceec20898656847f801f) | 
`public const string `[`CacheControl`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1a1ddaac83c024fcd3cb7ec74f8b3b7cf0) | 
`public const string `[`BGCExtension`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1a9643e723b971ab6a8a29f93b1cca75d6) | 
`public const string `[`JSONExtension`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1a374eb7c79157050c5ad712f1b7bb555b) | 

## Members

#### `public const string `[`ConditionURL`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1a1d000619ed8a61bf32c3b5de0465929b) 

#### `public const string `[`CodeURL`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1a5822d819bd703a19e92d73954f3e983b) 

#### `public const string `[`ToS3URL`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1a4109c85521401fd354cd079c4e44af7b) 

#### `public const string `[`PathSeparator`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1ad4a17af2332eceec20898656847f801f) 

#### `public const string `[`CacheControl`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1a1ddaac83c024fcd3cb7ec74f8b3b7cf0) 

#### `public const string `[`BGCExtension`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1a9643e723b971ab6a8a29f93b1cca75d6) 

#### `public const string `[`JSONExtension`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1a374eb7c79157050c5ad712f1b7bb555b) 

# namespace `BGC::Web::Utility` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`BGC::Web::Utility::Rest`](#class_b_g_c_1_1_web_1_1_utility_1_1_rest) | 

# class `BGC::Web::Utility::Rest` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# namespace `LightJson` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`enum `[`JsonValueType`](#namespace_light_json_1a4c881ff1639e6c95644e020503380072)            | Enumerates the types of Json values.
`class `[`LightJson::JsonArray`](#class_light_json_1_1_json_array) | Represents an ordered collection of JsonValues.
`class `[`LightJson::JsonObject`](#class_light_json_1_1_json_object) | Represents a key-value pair collection of [JsonValue](#struct_light_json_1_1_json_value) objects.
`struct `[`LightJson::JsonValue`](#struct_light_json_1_1_json_value) | A wrapper object that contains a valid JSON value.

## Members

#### `enum `[`JsonValueType`](#namespace_light_json_1a4c881ff1639e6c95644e020503380072) 

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
Null            | A null value.
Boolean            | A boolean value.
Number            | A number value.
String            | A string value.
Object            | An object value.
Array            | An array value.

Enumerates the types of Json values.

# class `LightJson::JsonArray` 

```
class LightJson::JsonArray
  : public IEnumerable< JsonValue >
```  

Represents an ordered collection of JsonValues.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`JsonArray`](#class_light_json_1_1_json_array_1ae32cc8acdd9b2c41d329d686e2b19c8b)`()` | Initializes a new instance of [JsonArray](#class_light_json_1_1_json_array).
`public inline  `[`JsonArray`](#class_light_json_1_1_json_array_1ae0f33f8a6a3935079ea82a0279db034d)`(params `[`JsonValue`](#struct_light_json_1_1_json_value)` values)` | Initializes a new instance of [JsonArray](#class_light_json_1_1_json_array), adding the given values to the collection.
`public inline `[`JsonArray`](#class_light_json_1_1_json_array)` `[`Add`](#class_light_json_1_1_json_array_1a4fec00492075faec359adfd0516079f6)`(`[`JsonValue`](#struct_light_json_1_1_json_value)` value)` | Adds the given value to this collection.
`public inline `[`JsonArray`](#class_light_json_1_1_json_array)` `[`Insert`](#class_light_json_1_1_json_array_1a827b534730281f6ca23030f8905816ed)`(int index,`[`JsonValue`](#struct_light_json_1_1_json_value)` value)` | Inserts the given value at the given index in this collection.
`public inline `[`JsonArray`](#class_light_json_1_1_json_array)` `[`Remove`](#class_light_json_1_1_json_array_1a8d7975b6ec154d649b811e712821df30)`(int index)` | Removes the value at the given index.
`public inline `[`JsonArray`](#class_light_json_1_1_json_array)` `[`Clear`](#class_light_json_1_1_json_array_1a06619d5afcf780f16fef53a111990873)`()` | Clears the contents of this collection.
`public inline bool `[`Contains`](#class_light_json_1_1_json_array_1aa5afbb6901cf3a3c510308bbd4ebff53)`(`[`JsonValue`](#struct_light_json_1_1_json_value)` item)` | Determines whether the given item is in the [JsonArray](#class_light_json_1_1_json_array).
`public inline int `[`IndexOf`](#class_light_json_1_1_json_array_1ae249097cc6b9fbbf75820a38fe64f013)`(`[`JsonValue`](#struct_light_json_1_1_json_value)` item)` | Determines the index of the given item in this [JsonArray](#class_light_json_1_1_json_array).
`public inline `[`IEnumerator](#class_i_enumerator)< [JsonValue`](#struct_light_json_1_1_json_value)` > `[`GetEnumerator`](#class_light_json_1_1_json_array_1ae19f189aac5c20140f0e062950a3d452)`()` | Returns an enumerator that iterates through the collection.
`public inline override string `[`ToString`](#class_light_json_1_1_json_array_1a9a9f767d21d0bb473cdc85a633fbfa24)`()` | Returns a JSON string representing the state of the array.
`public inline string `[`ToString`](#class_light_json_1_1_json_array_1a52b674abdd7bb49d7614d0c81405e650)`(bool pretty)` | Returns a JSON string representing the state of the array.

## Members

#### `public inline  `[`JsonArray`](#class_light_json_1_1_json_array_1ae32cc8acdd9b2c41d329d686e2b19c8b)`()` 

Initializes a new instance of [JsonArray](#class_light_json_1_1_json_array).

#### `public inline  `[`JsonArray`](#class_light_json_1_1_json_array_1ae0f33f8a6a3935079ea82a0279db034d)`(params `[`JsonValue`](#struct_light_json_1_1_json_value)` values)` 

Initializes a new instance of [JsonArray](#class_light_json_1_1_json_array), adding the given values to the collection.

#### Parameters
* `values` The values to be added to this collection.

#### `public inline `[`JsonArray`](#class_light_json_1_1_json_array)` `[`Add`](#class_light_json_1_1_json_array_1a4fec00492075faec359adfd0516079f6)`(`[`JsonValue`](#struct_light_json_1_1_json_value)` value)` 

Adds the given value to this collection.

#### Parameters
* `value` The value to be added.

#### Returns
Returns this collection.

#### `public inline `[`JsonArray`](#class_light_json_1_1_json_array)` `[`Insert`](#class_light_json_1_1_json_array_1a827b534730281f6ca23030f8905816ed)`(int index,`[`JsonValue`](#struct_light_json_1_1_json_value)` value)` 

Inserts the given value at the given index in this collection.

#### Parameters
* `index` The index where the given value will be inserted.

* `value` The value to be inserted into this collection.

#### Returns
Returns this collection.

#### `public inline `[`JsonArray`](#class_light_json_1_1_json_array)` `[`Remove`](#class_light_json_1_1_json_array_1a8d7975b6ec154d649b811e712821df30)`(int index)` 

Removes the value at the given index.

#### Parameters
* `index` The index of the value to be removed.

#### Returns
Return this collection.

#### `public inline `[`JsonArray`](#class_light_json_1_1_json_array)` `[`Clear`](#class_light_json_1_1_json_array_1a06619d5afcf780f16fef53a111990873)`()` 

Clears the contents of this collection.

#### Returns
Returns this collection.

#### `public inline bool `[`Contains`](#class_light_json_1_1_json_array_1aa5afbb6901cf3a3c510308bbd4ebff53)`(`[`JsonValue`](#struct_light_json_1_1_json_value)` item)` 

Determines whether the given item is in the [JsonArray](#class_light_json_1_1_json_array).

#### Parameters
* `item` The item to locate in the [JsonArray](#class_light_json_1_1_json_array).

#### Returns
Returns true if the item is found; otherwise, false.

#### `public inline int `[`IndexOf`](#class_light_json_1_1_json_array_1ae249097cc6b9fbbf75820a38fe64f013)`(`[`JsonValue`](#struct_light_json_1_1_json_value)` item)` 

Determines the index of the given item in this [JsonArray](#class_light_json_1_1_json_array).

#### Parameters
* `item` The item to locate in this [JsonArray](#class_light_json_1_1_json_array).

#### Returns
The index of the item, if found. Otherwise, returns -1.

#### `public inline `[`IEnumerator](#class_i_enumerator)< [JsonValue`](#struct_light_json_1_1_json_value)` > `[`GetEnumerator`](#class_light_json_1_1_json_array_1ae19f189aac5c20140f0e062950a3d452)`()` 

Returns an enumerator that iterates through the collection.

#### `public inline override string `[`ToString`](#class_light_json_1_1_json_array_1a9a9f767d21d0bb473cdc85a633fbfa24)`()` 

Returns a JSON string representing the state of the array.

The resulting string is safe to be inserted as is into dynamically generated JavaScript or JSON code.

#### `public inline string `[`ToString`](#class_light_json_1_1_json_array_1a52b674abdd7bb49d7614d0c81405e650)`(bool pretty)` 

Returns a JSON string representing the state of the array.

The resulting string is safe to be inserted as is into dynamically generated JavaScript or JSON code. 

#### Parameters
* `pretty` Indicates whether the resulting string should be formatted for human-readability.

# class `LightJson::JsonObject` 

```
class LightJson::JsonObject
  : public IEnumerable< KeyValuePair< string, JsonValue >>
  : public IEnumerable< JsonValue >
```  

Represents a key-value pair collection of [JsonValue](#struct_light_json_1_1_json_value) objects.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`JsonObject`](#class_light_json_1_1_json_object_1a0f4040f98e3c158f4d58169ac20190b8)`()` | Initializes a new instance of [JsonObject](#class_light_json_1_1_json_object).
`public inline `[`JsonObject`](#class_light_json_1_1_json_object)` `[`Add`](#class_light_json_1_1_json_object_1a6e1c73338d5bc119f44b49b15bbedd87)`(string key)` | Adds a key with a null value to this collection.
`public inline `[`JsonObject`](#class_light_json_1_1_json_object)` `[`Add`](#class_light_json_1_1_json_object_1a2cc644324f2d54d1a6202e7ac76da2d9)`(string key,`[`JsonValue`](#struct_light_json_1_1_json_value)` value)` | Adds a value associated with a key to this collection.
`public inline bool `[`Remove`](#class_light_json_1_1_json_object_1adc98c25e04ed78ace30c5eaf20f04100)`(string key)` | Removes a property with the given key.
`public inline `[`JsonObject`](#class_light_json_1_1_json_object)` `[`Clear`](#class_light_json_1_1_json_object_1aa027f615ef98dca30da9cad244d6e5c9)`()` | Clears the contents of this collection.
`public inline `[`JsonObject`](#class_light_json_1_1_json_object)` `[`Rename`](#class_light_json_1_1_json_object_1a8edbbc7db8b62b3790e48b88ed1fc199)`(string oldKey,string newKey)` | Changes the key of one of the items in the collection.
`public inline bool `[`ContainsKey`](#class_light_json_1_1_json_object_1a5d89b8efa4d1c8671cdeccb0008597bd)`(string key)` | Determines whether this collection contains an item assosiated with the given key.
`public inline bool `[`Contains`](#class_light_json_1_1_json_object_1a27dcb7437604de0852b649766d43632b)`(`[`JsonValue`](#struct_light_json_1_1_json_value)` value)` | Determines whether this collection contains the given [JsonValue](#struct_light_json_1_1_json_value).
`public inline `[`IEnumerator](#class_i_enumerator)< KeyValuePair< string, [JsonValue`](#struct_light_json_1_1_json_value)` > > `[`GetEnumerator`](#class_light_json_1_1_json_object_1a4ca7bec1fea376aeedfec84d26a0dec3)`()` | Returns an enumerator that iterates through this collection.
`public inline override string `[`ToString`](#class_light_json_1_1_json_object_1a6fb02c496d1126ea498b0061c0ec2ace)`()` | Returns a JSON string representing the state of the object.
`public inline string `[`ToString`](#class_light_json_1_1_json_object_1adcccb374aa5613d37e71c86766b7ed74)`(bool pretty)` | Returns a JSON string representing the state of the object.

## Members

#### `public inline  `[`JsonObject`](#class_light_json_1_1_json_object_1a0f4040f98e3c158f4d58169ac20190b8)`()` 

Initializes a new instance of [JsonObject](#class_light_json_1_1_json_object).

#### `public inline `[`JsonObject`](#class_light_json_1_1_json_object)` `[`Add`](#class_light_json_1_1_json_object_1a6e1c73338d5bc119f44b49b15bbedd87)`(string key)` 

Adds a key with a null value to this collection.

#### Parameters
* `key` The key of the property to be added.

Returns this [JsonObject](#class_light_json_1_1_json_object).

#### `public inline `[`JsonObject`](#class_light_json_1_1_json_object)` `[`Add`](#class_light_json_1_1_json_object_1a2cc644324f2d54d1a6202e7ac76da2d9)`(string key,`[`JsonValue`](#struct_light_json_1_1_json_value)` value)` 

Adds a value associated with a key to this collection.

#### Parameters
* `key` The key of the property to be added.

* `value` The value of the property to be added.

#### Returns
Returns this [JsonObject](#class_light_json_1_1_json_object).

#### `public inline bool `[`Remove`](#class_light_json_1_1_json_object_1adc98c25e04ed78ace30c5eaf20f04100)`(string key)` 

Removes a property with the given key.

#### Parameters
* `key` The key of the property to be removed.

#### Returns
Returns true if the given key is found and removed; otherwise, false.

#### `public inline `[`JsonObject`](#class_light_json_1_1_json_object)` `[`Clear`](#class_light_json_1_1_json_object_1aa027f615ef98dca30da9cad244d6e5c9)`()` 

Clears the contents of this collection.

#### Returns
Returns this [JsonObject](#class_light_json_1_1_json_object).

#### `public inline `[`JsonObject`](#class_light_json_1_1_json_object)` `[`Rename`](#class_light_json_1_1_json_object_1a8edbbc7db8b62b3790e48b88ed1fc199)`(string oldKey,string newKey)` 

Changes the key of one of the items in the collection.

This method has no effects if the *oldKey* does not exists. If the *newKey* already exists, the value will be overwritten. 

#### Parameters
* `oldKey` The name of the key to be changed.

* `newKey` The new name of the key.

#### Returns
Returns this [JsonObject](#class_light_json_1_1_json_object).

#### `public inline bool `[`ContainsKey`](#class_light_json_1_1_json_object_1a5d89b8efa4d1c8671cdeccb0008597bd)`(string key)` 

Determines whether this collection contains an item assosiated with the given key.

#### Parameters
* `key` The key to locate in this collection.

#### Returns
Returns true if the key is found; otherwise, false.

#### `public inline bool `[`Contains`](#class_light_json_1_1_json_object_1a27dcb7437604de0852b649766d43632b)`(`[`JsonValue`](#struct_light_json_1_1_json_value)` value)` 

Determines whether this collection contains the given [JsonValue](#struct_light_json_1_1_json_value).

#### Parameters
* `value` The value to locate in this collection.

#### Returns
Returns true if the value is found; otherwise, false.

#### `public inline `[`IEnumerator](#class_i_enumerator)< KeyValuePair< string, [JsonValue`](#struct_light_json_1_1_json_value)` > > `[`GetEnumerator`](#class_light_json_1_1_json_object_1a4ca7bec1fea376aeedfec84d26a0dec3)`()` 

Returns an enumerator that iterates through this collection.

#### `public inline override string `[`ToString`](#class_light_json_1_1_json_object_1a6fb02c496d1126ea498b0061c0ec2ace)`()` 

Returns a JSON string representing the state of the object.

The resulting string is safe to be inserted as is into dynamically generated JavaScript or JSON code.

#### `public inline string `[`ToString`](#class_light_json_1_1_json_object_1adcccb374aa5613d37e71c86766b7ed74)`(bool pretty)` 

Returns a JSON string representing the state of the object.

The resulting string is safe to be inserted as is into dynamically generated JavaScript or JSON code. 

#### Parameters
* `pretty` Indicates whether the resulting string should be formatted for human-readability.

# struct `LightJson::JsonValue` 

A wrapper object that contains a valid JSON value.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`JsonValue`](#struct_light_json_1_1_json_value_1afe1590a96226b96ffd244bda3abe9a36)`(bool? value)` | Initializes a new instance of the [JsonValue](#struct_light_json_1_1_json_value) struct, representing a Boolean value.
`public inline  `[`JsonValue`](#struct_light_json_1_1_json_value_1ac924b9376a443c78ac623942da0c250f)`(double? value)` | Initializes a new instance of the [JsonValue](#struct_light_json_1_1_json_value) struct, representing a Number value.
`public inline  `[`JsonValue`](#struct_light_json_1_1_json_value_1a416380937e88df42791a238c1d5aae96)`(string value)` | Initializes a new instance of the [JsonValue](#struct_light_json_1_1_json_value) struct, representing a String value.
`public inline  `[`JsonValue`](#struct_light_json_1_1_json_value_1a35f0a45bca47f6152f05edabf214c9ae)`(`[`JsonObject`](#class_light_json_1_1_json_object)` value)` | Initializes a new instance of the [JsonValue](#struct_light_json_1_1_json_value) struct, representing a [JsonObject](#class_light_json_1_1_json_object).
`public inline  `[`JsonValue`](#struct_light_json_1_1_json_value_1a13d54d60d670ab8b78334e71bb5e8bca)`(`[`JsonArray`](#class_light_json_1_1_json_array)` value)` | Initializes a new instance of the [JsonValue](#struct_light_json_1_1_json_value) struct, representing a Array reference value.
`public inline override bool `[`Equals`](#struct_light_json_1_1_json_value_1abe1592e2bafd40680852ad64b995af5d)`(object obj)` | Returns a value indicating whether this [JsonValue](#struct_light_json_1_1_json_value) is equal to the given object.
`public inline override int `[`GetHashCode`](#struct_light_json_1_1_json_value_1ae0e1b9ad76473a4c7a3524661c011987)`()` | Returns a hash code for this [JsonValue](#struct_light_json_1_1_json_value).
`public inline override string `[`ToString`](#struct_light_json_1_1_json_value_1a168567e4dc7688f0bffab2e5382f47b5)`()` | Returns a JSON string representing the state of the object.
`public inline string `[`ToString`](#struct_light_json_1_1_json_value_1a2c3d9d9e761c81a87e7c5618f7cd28e4)`(bool pretty)` | Returns a JSON string representing the state of the object.

## Members

#### `public inline  `[`JsonValue`](#struct_light_json_1_1_json_value_1afe1590a96226b96ffd244bda3abe9a36)`(bool? value)` 

Initializes a new instance of the [JsonValue](#struct_light_json_1_1_json_value) struct, representing a Boolean value.

#### Parameters
* `value` The value to be wrapped.

#### `public inline  `[`JsonValue`](#struct_light_json_1_1_json_value_1ac924b9376a443c78ac623942da0c250f)`(double? value)` 

Initializes a new instance of the [JsonValue](#struct_light_json_1_1_json_value) struct, representing a Number value.

#### Parameters
* `value` The value to be wrapped.

#### `public inline  `[`JsonValue`](#struct_light_json_1_1_json_value_1a416380937e88df42791a238c1d5aae96)`(string value)` 

Initializes a new instance of the [JsonValue](#struct_light_json_1_1_json_value) struct, representing a String value.

#### Parameters
* `value` The value to be wrapped.

#### `public inline  `[`JsonValue`](#struct_light_json_1_1_json_value_1a35f0a45bca47f6152f05edabf214c9ae)`(`[`JsonObject`](#class_light_json_1_1_json_object)` value)` 

Initializes a new instance of the [JsonValue](#struct_light_json_1_1_json_value) struct, representing a [JsonObject](#class_light_json_1_1_json_object).

#### Parameters
* `value` The value to be wrapped.

#### `public inline  `[`JsonValue`](#struct_light_json_1_1_json_value_1a13d54d60d670ab8b78334e71bb5e8bca)`(`[`JsonArray`](#class_light_json_1_1_json_array)` value)` 

Initializes a new instance of the [JsonValue](#struct_light_json_1_1_json_value) struct, representing a Array reference value.

#### Parameters
* `value` The value to be wrapped.

#### `public inline override bool `[`Equals`](#struct_light_json_1_1_json_value_1abe1592e2bafd40680852ad64b995af5d)`(object obj)` 

Returns a value indicating whether this [JsonValue](#struct_light_json_1_1_json_value) is equal to the given object.

#### Parameters
* `obj` The object to test.

#### `public inline override int `[`GetHashCode`](#struct_light_json_1_1_json_value_1ae0e1b9ad76473a4c7a3524661c011987)`()` 

Returns a hash code for this [JsonValue](#struct_light_json_1_1_json_value).

#### `public inline override string `[`ToString`](#struct_light_json_1_1_json_value_1a168567e4dc7688f0bffab2e5382f47b5)`()` 

Returns a JSON string representing the state of the object.

The resulting string is safe to be inserted as is into dynamically generated JavaScript or JSON code.

#### `public inline string `[`ToString`](#struct_light_json_1_1_json_value_1a2c3d9d9e761c81a87e7c5618f7cd28e4)`(bool pretty)` 

Returns a JSON string representing the state of the object.

The resulting string is safe to be inserted as is into dynamically generated JavaScript or JSON code. 

#### Parameters
* `pretty` Indicates whether the resulting string should be formatted for human-readability.

# namespace `LightJson::Serialization` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`LightJson::Serialization::JsonParseException`](#class_light_json_1_1_serialization_1_1_json_parse_exception) | The exception that is thrown when a JSON message cannot be parsed.
`class `[`LightJson::Serialization::JsonReader`](#class_light_json_1_1_serialization_1_1_json_reader) | Represents a reader that can read JsonValues.
`class `[`LightJson::Serialization::JsonSerializationException`](#class_light_json_1_1_serialization_1_1_json_serialization_exception) | The exception that is thrown when a JSON value cannot be serialized.
`class `[`LightJson::Serialization::JsonWriter`](#class_light_json_1_1_serialization_1_1_json_writer) | Represents a writer that can write string representations of JsonValues.
`class `[`LightJson::Serialization::TextScanner`](#class_light_json_1_1_serialization_1_1_text_scanner) | Represents a text scanner that reads one character at a time.
`struct `[`LightJson::Serialization::TextPosition`](#struct_light_json_1_1_serialization_1_1_text_position) | Represents a position within a plain text resource.

# class `LightJson::Serialization::JsonParseException` 

```
class LightJson::Serialization::JsonParseException
  : public Exception
```  

The exception that is thrown when a JSON message cannot be parsed.

This exception is only intended to be thrown by [LightJson](#namespace_light_json).

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`JsonParseException`](#class_light_json_1_1_serialization_1_1_json_parse_exception_1acb5df85d11392122cfb6992b22bb2b21)`()` | Initializes a new instance of [JsonParseException](#class_light_json_1_1_serialization_1_1_json_parse_exception).
`public inline  `[`JsonParseException`](#class_light_json_1_1_serialization_1_1_json_parse_exception_1a5fa3df142295ebde043b2566f6093a3d)`(`[`ErrorType`](#class_light_json_1_1_serialization_1_1_json_parse_exception_1a9157596805755c8307bfbd1b3e937684)` type,`[`TextPosition`](#struct_light_json_1_1_serialization_1_1_text_position)` position)` | Initializes a new instance of [JsonParseException](#class_light_json_1_1_serialization_1_1_json_parse_exception) with the given error type and position.
`public inline  `[`JsonParseException`](#class_light_json_1_1_serialization_1_1_json_parse_exception_1a7ebac47381d0a5fe717e28010c3a0875)`(string message,`[`ErrorType`](#class_light_json_1_1_serialization_1_1_json_parse_exception_1a9157596805755c8307bfbd1b3e937684)` type,`[`TextPosition`](#struct_light_json_1_1_serialization_1_1_text_position)` position)` | Initializes a new instance of [JsonParseException](#class_light_json_1_1_serialization_1_1_json_parse_exception) with the given message, error type, and position.

## Members

#### `public inline  `[`JsonParseException`](#class_light_json_1_1_serialization_1_1_json_parse_exception_1acb5df85d11392122cfb6992b22bb2b21)`()` 

Initializes a new instance of [JsonParseException](#class_light_json_1_1_serialization_1_1_json_parse_exception).

#### `public inline  `[`JsonParseException`](#class_light_json_1_1_serialization_1_1_json_parse_exception_1a5fa3df142295ebde043b2566f6093a3d)`(`[`ErrorType`](#class_light_json_1_1_serialization_1_1_json_parse_exception_1a9157596805755c8307bfbd1b3e937684)` type,`[`TextPosition`](#struct_light_json_1_1_serialization_1_1_text_position)` position)` 

Initializes a new instance of [JsonParseException](#class_light_json_1_1_serialization_1_1_json_parse_exception) with the given error type and position.

#### Parameters
* `type` The error type that describes the cause of the error.

* `position` The position in the text where the error occurred.

#### `public inline  `[`JsonParseException`](#class_light_json_1_1_serialization_1_1_json_parse_exception_1a7ebac47381d0a5fe717e28010c3a0875)`(string message,`[`ErrorType`](#class_light_json_1_1_serialization_1_1_json_parse_exception_1a9157596805755c8307bfbd1b3e937684)` type,`[`TextPosition`](#struct_light_json_1_1_serialization_1_1_text_position)` position)` 

Initializes a new instance of [JsonParseException](#class_light_json_1_1_serialization_1_1_json_parse_exception) with the given message, error type, and position.

#### Parameters
* `message` The message that describes the error.

* `type` The error type that describes the cause of the error.

* `position` The position in the text where the error occurred.

# class `LightJson::Serialization::JsonReader` 

Represents a reader that can read JsonValues.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `LightJson::Serialization::JsonSerializationException` 

```
class LightJson::Serialization::JsonSerializationException
  : public Exception
```  

The exception that is thrown when a JSON value cannot be serialized.

This exception is only intended to be thrown by [LightJson](#namespace_light_json).

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`JsonSerializationException`](#class_light_json_1_1_serialization_1_1_json_serialization_exception_1a1246095f09c9e2a13fe5f9900bb0b8e4)`()` | Initializes a new instance of [JsonSerializationException](#class_light_json_1_1_serialization_1_1_json_serialization_exception).
`public inline  `[`JsonSerializationException`](#class_light_json_1_1_serialization_1_1_json_serialization_exception_1a4fba8349d350728ae1417e05edf6704b)`(`[`ErrorType`](#class_light_json_1_1_serialization_1_1_json_serialization_exception_1a5f46993afb6bbbb9f3a3d8981281af20)` type)` | Initializes a new instance of [JsonSerializationException](#class_light_json_1_1_serialization_1_1_json_serialization_exception) with the given error type.
`public inline  `[`JsonSerializationException`](#class_light_json_1_1_serialization_1_1_json_serialization_exception_1af97ceaee9d7193df2a70b0ac5db33e63)`(string message,`[`ErrorType`](#class_light_json_1_1_serialization_1_1_json_serialization_exception_1a5f46993afb6bbbb9f3a3d8981281af20)` type)` | Initializes a new instance of [JsonSerializationException](#class_light_json_1_1_serialization_1_1_json_serialization_exception) with the given message and error type.

## Members

#### `public inline  `[`JsonSerializationException`](#class_light_json_1_1_serialization_1_1_json_serialization_exception_1a1246095f09c9e2a13fe5f9900bb0b8e4)`()` 

Initializes a new instance of [JsonSerializationException](#class_light_json_1_1_serialization_1_1_json_serialization_exception).

#### `public inline  `[`JsonSerializationException`](#class_light_json_1_1_serialization_1_1_json_serialization_exception_1a4fba8349d350728ae1417e05edf6704b)`(`[`ErrorType`](#class_light_json_1_1_serialization_1_1_json_serialization_exception_1a5f46993afb6bbbb9f3a3d8981281af20)` type)` 

Initializes a new instance of [JsonSerializationException](#class_light_json_1_1_serialization_1_1_json_serialization_exception) with the given error type.

#### Parameters
* `type` The error type that describes the cause of the error.

#### `public inline  `[`JsonSerializationException`](#class_light_json_1_1_serialization_1_1_json_serialization_exception_1af97ceaee9d7193df2a70b0ac5db33e63)`(string message,`[`ErrorType`](#class_light_json_1_1_serialization_1_1_json_serialization_exception_1a5f46993afb6bbbb9f3a3d8981281af20)` type)` 

Initializes a new instance of [JsonSerializationException](#class_light_json_1_1_serialization_1_1_json_serialization_exception) with the given message and error type.

#### Parameters
* `message` The message that describes the error.

* `type` The error type that describes the cause of the error.

# class `LightJson::Serialization::JsonWriter` 

```
class LightJson::Serialization::JsonWriter
  : public IDisposable
```  

Represents a writer that can write string representations of JsonValues.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`JsonWriter`](#class_light_json_1_1_serialization_1_1_json_writer_1a941ea8e7c31ff7da8808746f81d7aff0)`()` | Initializes a new instance of [JsonWriter](#class_light_json_1_1_serialization_1_1_json_writer).
`public inline  `[`JsonWriter`](#class_light_json_1_1_serialization_1_1_json_writer_1a4a6b01db0ae19bfab52a15fff0bd1970)`(bool pretty)` | Initializes a new instance of [JsonWriter](#class_light_json_1_1_serialization_1_1_json_writer).
`public inline string `[`Serialize`](#class_light_json_1_1_serialization_1_1_json_writer_1a3d80710745c91fdbe678f976cdc908c6)`(`[`JsonValue`](#struct_light_json_1_1_json_value)` jsonValue)` | Returns a string representation of the given [JsonValue](#struct_light_json_1_1_json_value).
`public inline void `[`Dispose`](#class_light_json_1_1_serialization_1_1_json_writer_1a1f69da8e4e0ef5831444d96a9f72f844)`()` | Releases all the resources used by this object.

## Members

#### `public inline  `[`JsonWriter`](#class_light_json_1_1_serialization_1_1_json_writer_1a941ea8e7c31ff7da8808746f81d7aff0)`()` 

Initializes a new instance of [JsonWriter](#class_light_json_1_1_serialization_1_1_json_writer).

#### `public inline  `[`JsonWriter`](#class_light_json_1_1_serialization_1_1_json_writer_1a4a6b01db0ae19bfab52a15fff0bd1970)`(bool pretty)` 

Initializes a new instance of [JsonWriter](#class_light_json_1_1_serialization_1_1_json_writer).

#### Parameters
* `pretty` A value indicating whether the output of the writer should be human-readable.

#### `public inline string `[`Serialize`](#class_light_json_1_1_serialization_1_1_json_writer_1a3d80710745c91fdbe678f976cdc908c6)`(`[`JsonValue`](#struct_light_json_1_1_json_value)` jsonValue)` 

Returns a string representation of the given [JsonValue](#struct_light_json_1_1_json_value).

#### Parameters
* `jsonValue` The [JsonValue](#struct_light_json_1_1_json_value) to serialize.

#### `public inline void `[`Dispose`](#class_light_json_1_1_serialization_1_1_json_writer_1a1f69da8e4e0ef5831444d96a9f72f844)`()` 

Releases all the resources used by this object.

# class `LightJson::Serialization::TextScanner` 

Represents a text scanner that reads one character at a time.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`TextScanner`](#class_light_json_1_1_serialization_1_1_text_scanner_1a9799580b075706faec14cb502755660c)`(TextReader reader)` | Initializes a new instance of [TextScanner](#class_light_json_1_1_serialization_1_1_text_scanner).
`public inline char `[`Peek`](#class_light_json_1_1_serialization_1_1_text_scanner_1ae3dcba6bac7152398498a57be9f327f9)`()` | Reads the next character in the stream without changing the current position.
`public inline char `[`Read`](#class_light_json_1_1_serialization_1_1_text_scanner_1af240c088f37c2b70d9f898964e4e155f)`()` | Reads the next character in the stream, advancing the text position.
`public inline void `[`SkipWhitespace`](#class_light_json_1_1_serialization_1_1_text_scanner_1a5cb96d47ba47baf23c2202e0eb5db4b3)`()` | Advances the scanner to next non-whitespace character.
`public inline void `[`Assert`](#class_light_json_1_1_serialization_1_1_text_scanner_1a188dbfe6bf38640fe99cf63c70d57bbb)`(char next)` | Verifies that the given character matches the next character in the stream. If the characters do not match, an exception will be thrown.
`public inline void `[`Assert`](#class_light_json_1_1_serialization_1_1_text_scanner_1a420bd647b3b845546a239af0707069a8)`(string next)` | Verifies that the given string matches the next characters in the stream. If the strings do not match, an exception will be thrown.

## Members

#### `public inline  `[`TextScanner`](#class_light_json_1_1_serialization_1_1_text_scanner_1a9799580b075706faec14cb502755660c)`(TextReader reader)` 

Initializes a new instance of [TextScanner](#class_light_json_1_1_serialization_1_1_text_scanner).

#### Parameters
* `reader` The TextReader to read the text.

#### `public inline char `[`Peek`](#class_light_json_1_1_serialization_1_1_text_scanner_1ae3dcba6bac7152398498a57be9f327f9)`()` 

Reads the next character in the stream without changing the current position.

#### `public inline char `[`Read`](#class_light_json_1_1_serialization_1_1_text_scanner_1af240c088f37c2b70d9f898964e4e155f)`()` 

Reads the next character in the stream, advancing the text position.

#### `public inline void `[`SkipWhitespace`](#class_light_json_1_1_serialization_1_1_text_scanner_1a5cb96d47ba47baf23c2202e0eb5db4b3)`()` 

Advances the scanner to next non-whitespace character.

#### `public inline void `[`Assert`](#class_light_json_1_1_serialization_1_1_text_scanner_1a188dbfe6bf38640fe99cf63c70d57bbb)`(char next)` 

Verifies that the given character matches the next character in the stream. If the characters do not match, an exception will be thrown.

#### Parameters
* `next` The expected character.

#### `public inline void `[`Assert`](#class_light_json_1_1_serialization_1_1_text_scanner_1a420bd647b3b845546a239af0707069a8)`(string next)` 

Verifies that the given string matches the next characters in the stream. If the strings do not match, an exception will be thrown.

#### Parameters
* `next` The expected string.

# struct `LightJson::Serialization::TextPosition` 

Represents a position within a plain text resource.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public long `[`column`](#struct_light_json_1_1_serialization_1_1_text_position_1aac03bf3e1eaa383b32bfaa75622eb2f6) | The column position, 0-based.
`public long `[`line`](#struct_light_json_1_1_serialization_1_1_text_position_1a216a047b931194544c19b8ba57c81066) | The line position, 0-based.

## Members

#### `public long `[`column`](#struct_light_json_1_1_serialization_1_1_text_position_1aac03bf3e1eaa383b32bfaa75622eb2f6) 

The column position, 0-based.

#### `public long `[`line`](#struct_light_json_1_1_serialization_1_1_text_position_1a216a047b931194544c19b8ba57c81066) 

The line position, 0-based.

# class `BGC::Web::AWSServer::BodyKeys` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public const string `[`Oganization`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1_1_body_keys_1a63f6dc7347b0b4a17490f01396f61c86) | 
`public const string `[`Condition`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1_1_body_keys_1a8c0bdc6dfd813a0d135e91c015104605) | 
`public const string `[`FileName`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1_1_body_keys_1a6c139f1794ca2defb0093b3d3e91eaed) | 
`public const string `[`Content`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1_1_body_keys_1a547accda3d0c1aa3a0053f6bac5ab294) | 
`public const string `[`Study`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1_1_body_keys_1aee92c12114c749bc10ce352a33bddea3) | 
`public const string `[`Game`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1_1_body_keys_1a17532001df04840d1976c54d317324f1) | 
`public const string `[`Code`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1_1_body_keys_1a35a8dfdae63a3b02370618577abf3143) | 

## Members

#### `public const string `[`Oganization`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1_1_body_keys_1a63f6dc7347b0b4a17490f01396f61c86) 

#### `public const string `[`Condition`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1_1_body_keys_1a8c0bdc6dfd813a0d135e91c015104605) 

#### `public const string `[`FileName`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1_1_body_keys_1a6c139f1794ca2defb0093b3d3e91eaed) 

#### `public const string `[`Content`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1_1_body_keys_1a547accda3d0c1aa3a0053f6bac5ab294) 

#### `public const string `[`Study`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1_1_body_keys_1aee92c12114c749bc10ce352a33bddea3) 

#### `public const string `[`Game`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1_1_body_keys_1a17532001df04840d1976c54d317324f1) 

#### `public const string `[`Code`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1_1_body_keys_1a35a8dfdae63a3b02370618577abf3143) 

# class `Exception` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::Web::AWSServer::HeaderKeys` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public const string `[`ApiKey`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1_1_header_keys_1ae45b31d3912b0c3274abe58e0c9217f4) | 
`public const string `[`CacheControl`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1_1_header_keys_1a46899841cfd1dbdb20b94f5f9b5f8f26) | 

## Members

#### `public const string `[`ApiKey`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1_1_header_keys_1ae45b31d3912b0c3274abe58e0c9217f4) 

#### `public const string `[`CacheControl`](#class_b_g_c_1_1_web_1_1_a_w_s_server_1_1_header_keys_1a46899841cfd1dbdb20b94f5f9b5f8f26) 

# class `ICollection` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `IDisposable` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `IEnumerable` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `IEnumerable< KeyValuePair< string, JsonValue >>` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `IEnumerator` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `IntListContainerTests` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline void `[`TestBracketAccess`](#class_int_list_container_tests_1af36c45228ffbae050052d18532d21659)`()` | 
`public inline void `[`TestCount`](#class_int_list_container_tests_1ad2f9f09b541051bb1bab3fa0ed92a0a2)`()` | 
`public inline void `[`TestEquals`](#class_int_list_container_tests_1ae359a1d399df733c66a208a1a691516f)`()` | 

## Members

#### `public inline void `[`TestBracketAccess`](#class_int_list_container_tests_1af36c45228ffbae050052d18532d21659)`()` 

#### `public inline void `[`TestCount`](#class_int_list_container_tests_1ad2f9f09b541051bb1bab3fa0ed92a0a2)`()` 

#### `public inline void `[`TestEquals`](#class_int_list_container_tests_1ae359a1d399df733c66a208a1a691516f)`()` 

# class `LightJson::JsonArray::JsonArrayDebugView` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`JsonArrayDebugView`](#class_light_json_1_1_json_array_1_1_json_array_debug_view_1ad890eb6fa60f116b0fdac7bf6a194422)`(`[`JsonArray`](#class_light_json_1_1_json_array)` jsonArray)` | 

## Members

#### `public inline  `[`JsonArrayDebugView`](#class_light_json_1_1_json_array_1_1_json_array_debug_view_1ad890eb6fa60f116b0fdac7bf6a194422)`(`[`JsonArray`](#class_light_json_1_1_json_array)` jsonArray)` 

# class `LightJson::JsonObject::JsonObjectDebugView` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`JsonObjectDebugView`](#class_light_json_1_1_json_object_1_1_json_object_debug_view_1abc8f2f1fa0008d8dc295f5f9d26d0ab5)`(`[`JsonObject`](#class_light_json_1_1_json_object)` jsonObject)` | 

## Members

#### `public inline  `[`JsonObjectDebugView`](#class_light_json_1_1_json_object_1_1_json_object_debug_view_1abc8f2f1fa0008d8dc295f5f9d26d0ab5)`(`[`JsonObject`](#class_light_json_1_1_json_object)` jsonObject)` 

# class `LightJson::JsonValue::JsonValueDebugView` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`JsonValueDebugView`](#class_light_json_1_1_json_value_1_1_json_value_debug_view_1ab3ec2331cfbd4ecd74f7fe40cd4e8611)`(`[`JsonValue`](#struct_light_json_1_1_json_value)` jsonValue)` | 

## Members

#### `public inline  `[`JsonValueDebugView`](#class_light_json_1_1_json_value_1_1_json_value_debug_view_1ab3ec2331cfbd4ecd74f7fe40cd4e8611)`(`[`JsonValue`](#struct_light_json_1_1_json_value)` jsonValue)` 

# class `LightJson::JsonObject::JsonObjectDebugView::KeyValuePair` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`KeyValuePair`](#class_light_json_1_1_json_object_1_1_json_object_debug_view_1_1_key_value_pair_1a95ae927fe46e059f4a183f5d5b28669e)`(string key,`[`JsonValue`](#struct_light_json_1_1_json_value)` value)` | 

## Members

#### `public inline  `[`KeyValuePair`](#class_light_json_1_1_json_object_1_1_json_object_debug_view_1_1_key_value_pair_1a95ae927fe46e059f4a183f5d5b28669e)`(string key,`[`JsonValue`](#struct_light_json_1_1_json_value)` value)` 

# class `MonoBehaviour` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `PropertyAttribute` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::Utility::BgcToJson::RequiredFields` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public const string `[`MetaData`](#class_b_g_c_1_1_utility_1_1_bgc_to_json_1_1_required_fields_1a17ef2340686996d08aef905e5f6b8476) | 
`public const string `[`Data`](#class_b_g_c_1_1_utility_1_1_bgc_to_json_1_1_required_fields_1a67175522e63f2be6cb0092a3589c4013) | 

## Members

#### `public const string `[`MetaData`](#class_b_g_c_1_1_utility_1_1_bgc_to_json_1_1_required_fields_1a17ef2340686996d08aef905e5f6b8476) 

#### `public const string `[`Data`](#class_b_g_c_1_1_utility_1_1_bgc_to_json_1_1_required_fields_1a67175522e63f2be6cb0092a3589c4013) 

Generated by [Moxygen](https://sourcey.com/moxygen)