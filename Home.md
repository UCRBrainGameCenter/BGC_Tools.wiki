# Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public function `[`toggleVisibility`](#dynsections_8js_1a1922c462474df7dfd18741c961d59a25)`(linkObj)`            | 
`public function `[`updateStripes`](#dynsections_8js_1a8f7493ad859d4fbf2523917511ee7177)`()`            | 
`public function `[`toggleLevel`](#dynsections_8js_1a19f577cc1ba571396a85bb1f48bf4df2)`(level)`            | 
`public function `[`toggleFolder`](#dynsections_8js_1af244da4527af2d845dca04f5656376cd)`(id)`            | 
`public function `[`toggleInherit`](#dynsections_8js_1ac057b640b17ff32af11ced151c9305b4)`(id)`            | 
`public `[`b`](#jquery_8js_1a2fa551895933fae935a0a6b87282241d)` `[`extend`](#jquery_8js_1a5fb206c91c64d1be35fde236706eab86)`({cssHooks:{opacity:{get:function(bw, bv){`[`if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bv){var e=[Z](#jquery_8js_1adc18d83abfd9f87d396e8fd6b6ac0fe1)(bw,"opacity","opacity");return e===""?"1":e}else{return bw.style.opacity}}}}, cssNumber:{fillOpacity:true, fontWeight:true, lineHeight:true, opacity:true, orphans:true, widows:true, zIndex:true, zoom:true}, cssProps:{"float":b.support.cssFloat?"cssFloat":"styleFloat"}, style:function(bx, bw, bD, by){[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(!bx\|\|bx.nodeType===3\|\|bx.nodeType===8\|\|!bx.style){return}var bB, bC, bz=b.camelCase(bw), bv=bx.style, bE=b.cssHooks[bz];bw=b.cssProps[bz]\|\|bz;[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bD!==[L](#jquery_8js_1a38ee4c0b5f4fe2a18d0c783af540d253)){bC=typeof bD;[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bC==="string"&&(bB=I.exec(bD))){bD=(+(bB[1]+1)*+bB[2])+parseFloat([b.css](#jquery_8js_1a89ad527fcd82c01ebb587332f5b4fcd4)(bx, bw));bC="number"}if(bD==null\|\|bC==="number"&&isNaN(bD)){return}[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bC==="number"&&!b.cssNumber[bz]){bD+="px"}if(!bE\|\|!("set"in bE)\|\|(bD=bE.set(bx, bD))!==[L](#jquery_8js_1a38ee4c0b5f4fe2a18d0c783af540d253)){try{bv[bw]=bD}catch(bA){}}}else{[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bE &&"get"in bE &&(bB=bE.get(bx, false, by))!==[L](#jquery_8js_1a38ee4c0b5f4fe2a18d0c783af540d253)){return bB}return bv[bw]}}, css:function(by, bx, bv){var bw, e;bx=b.camelCase(bx);e=b.cssHooks[bx];bx=b.cssProps[bx]\|\|bx;[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bx==="cssFloat"){bx="float"}if(e &&"get"in e &&(bw=e.get(by, true, bv))!==[L](#jquery_8js_1a38ee4c0b5f4fe2a18d0c783af540d253)){return bw}else{[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)([Z](#jquery_8js_1adc18d83abfd9f87d396e8fd6b6ac0fe1)){return [Z`](#jquery_8js_1adc18d83abfd9f87d396e8fd6b6ac0fe1)(by, bx)}}}, swap:function(bx, bw, by){var e={};for(var bv in bw){e[bv]=bx.style[bv];bx.style[bv]=bw[bv]}by.call(bx);for(bv in bw)`{bx.style[bv]=e[bv]}}})`            | 
`public `[`b`](#jquery_8js_1a2fa551895933fae935a0a6b87282241d)` `[`each`](#jquery_8js_1a871ff39db627c54c710a3e9909b8234c)`(function(bv, e){b.cssHooks`[`e]={get:function(by, bx, bw){var bz;[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bx){[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(by.offsetWidth!==0){return [p](#jquery_8js_1a2335e57f79b6acfb6de59c235dc8a83e)(by, e, bw)}else{b.swap(by, a7, function(){bz=[p](#jquery_8js_1a2335e57f79b6acfb6de59c235dc8a83e)(by, e, bw)})}return bz}}, set:function(bw, bx){[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bc.test(bx)){bx=parseFloat(bx);[if`](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bx >=0)`{return bx+"px"}}else{return bx}}}})`            | 
`public  `[`if`](#jquery_8js_1a9db6d45a025ad692282fe23e69eeba43)`(!b.support. opacity)`            | 
`public  `[`b`](#jquery_8js_1a2fa551895933fae935a0a6b87282241d)`(function(){`[`if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(!b.support.reliableMarginRight){b.cssHooks.marginRight={get:function(bw, bv){var e;b.swap(bw,{display:"inline-block"}, function(){[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bv){e=[Z`](#jquery_8js_1adc18d83abfd9f87d396e8fd6b6ac0fe1)(bw,"margin-right","marginRight")}else{e=bw.style.marginRight}})`;return e}}}})`            | 
`public  `[`if`](#jquery_8js_1a30d3d2cd5b567c9f31b2aa30b9cb3bb8)`(av.defaultView &&av.defaultView. getComputedStyle)`            | 
`public  `[`if`](#jquery_8js_1a2c54bd8ed7482e89d19331ba61fe221c)`(av.documentElement. currentStyle)`            | 
`public function `[`p`](#jquery_8js_1a2335e57f79b6acfb6de59c235dc8a83e)`(by,bw,bv)`            | 
`public  `[`if`](#jquery_8js_1a42cbfadee2b4749e8f699ea8d745a0e4)`(b.expr &&b.expr. filters)`            | 
`public function `[`convertToId`](#search_8js_1a196a29bd5a5ee7cd5b485e0753a49e57)`(search)`            | 
`public function `[`getXPos`](#search_8js_1a76d24aea0009f892f8ccc31d941c0a2b)`(item)`            | 
`public function `[`getYPos`](#search_8js_1a8d7b405228661d7b6216b6925d2b8a69)`(item)`            | 
`public function `[`SearchBox`](#search_8js_1a52066106482f8136aa9e0ec859e8188f)`(name,resultsPath,inFrame,label)`            | 
`public function `[`SearchResults`](#search_8js_1a9189b9f7a32b6bc78240f40348f7fe03)`(name)`            | 
`public function `[`setKeyActions`](#search_8js_1a98192fa2929bb8e4b0a890a4909ab9b2)`(elem,action)`            | 
`public function `[`setClassAttr`](#search_8js_1a499422fc054a5278ae32801ec0082c56)`(elem,attr)`            | 
`public function `[`createResults`](#search_8js_1a6b2c651120de3ed1dcf0d85341d51895)`()`            | 
`public function `[`init_search`](#search_8js_1ae95ec7d5d450d0a8d6928a594798aaf4)`()`            | 
`public  `[`if`](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)`(! window)`            | 
`public function `[`show`](#svgpan_8js_1aa8d9f2083cafa2af98efafed94901079)`()`            | Show the graph in the middle of the view, scaled to fit
`public function `[`init`](#svgpan_8js_1a898016c74bec720a57cce798a2ed4ee2)`(evt)`            | Register handlers
`namespace `[`BGC::DataStructures::Generic`](#namespace_b_g_c_1_1_data_structures_1_1_generic) | 
`namespace `[`BGC::Extensions`](#namespace_b_g_c_1_1_extensions) | 
`namespace `[`BGC::Utility`](#namespace_b_g_c_1_1_utility) | 
`namespace `[`BGC::Utility::Math`](#namespace_b_g_c_1_1_utility_1_1_math) | 
`class `[`ICollection`](#class_i_collection) | 
`class `[`IEnumerator`](#class_i_enumerator) | 
`class `[`MonoBehaviour`](#class_mono_behaviour) | 

## Members

#### `public function `[`toggleVisibility`](#dynsections_8js_1a1922c462474df7dfd18741c961d59a25)`(linkObj)` 

#### `public function `[`updateStripes`](#dynsections_8js_1a8f7493ad859d4fbf2523917511ee7177)`()` 

#### `public function `[`toggleLevel`](#dynsections_8js_1a19f577cc1ba571396a85bb1f48bf4df2)`(level)` 

#### `public function `[`toggleFolder`](#dynsections_8js_1af244da4527af2d845dca04f5656376cd)`(id)` 

#### `public function `[`toggleInherit`](#dynsections_8js_1ac057b640b17ff32af11ced151c9305b4)`(id)` 

#### `public `[`b`](#jquery_8js_1a2fa551895933fae935a0a6b87282241d)` `[`extend`](#jquery_8js_1a5fb206c91c64d1be35fde236706eab86)`({cssHooks:{opacity:{get:function(bw, bv){`[`if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bv){var e=[Z](#jquery_8js_1adc18d83abfd9f87d396e8fd6b6ac0fe1)(bw,"opacity","opacity");return e===""?"1":e}else{return bw.style.opacity}}}}, cssNumber:{fillOpacity:true, fontWeight:true, lineHeight:true, opacity:true, orphans:true, widows:true, zIndex:true, zoom:true}, cssProps:{"float":b.support.cssFloat?"cssFloat":"styleFloat"}, style:function(bx, bw, bD, by){[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(!bx||bx.nodeType===3||bx.nodeType===8||!bx.style){return}var bB, bC, bz=b.camelCase(bw), bv=bx.style, bE=b.cssHooks[bz];bw=b.cssProps[bz]||bz;[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bD!==[L](#jquery_8js_1a38ee4c0b5f4fe2a18d0c783af540d253)){bC=typeof bD;[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bC==="string"&&(bB=I.exec(bD))){bD=(+(bB[1]+1)*+bB[2])+parseFloat([b.css](#jquery_8js_1a89ad527fcd82c01ebb587332f5b4fcd4)(bx, bw));bC="number"}if(bD==null||bC==="number"&&isNaN(bD)){return}[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bC==="number"&&!b.cssNumber[bz]){bD+="px"}if(!bE||!("set"in bE)||(bD=bE.set(bx, bD))!==[L](#jquery_8js_1a38ee4c0b5f4fe2a18d0c783af540d253)){try{bv[bw]=bD}catch(bA){}}}else{[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bE &&"get"in bE &&(bB=bE.get(bx, false, by))!==[L](#jquery_8js_1a38ee4c0b5f4fe2a18d0c783af540d253)){return bB}return bv[bw]}}, css:function(by, bx, bv){var bw, e;bx=b.camelCase(bx);e=b.cssHooks[bx];bx=b.cssProps[bx]||bx;[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bx==="cssFloat"){bx="float"}if(e &&"get"in e &&(bw=e.get(by, true, bv))!==[L](#jquery_8js_1a38ee4c0b5f4fe2a18d0c783af540d253)){return bw}else{[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)([Z](#jquery_8js_1adc18d83abfd9f87d396e8fd6b6ac0fe1)){return [Z`](#jquery_8js_1adc18d83abfd9f87d396e8fd6b6ac0fe1)(by, bx)}}}, swap:function(bx, bw, by){var e={};for(var bv in bw){e[bv]=bx.style[bv];bx.style[bv]=bw[bv]}by.call(bx);for(bv in bw)`{bx.style[bv]=e[bv]}}})` 

#### `public `[`b`](#jquery_8js_1a2fa551895933fae935a0a6b87282241d)` `[`each`](#jquery_8js_1a871ff39db627c54c710a3e9909b8234c)`(function(bv, e){b.cssHooks`[`e]={get:function(by, bx, bw){var bz;[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bx){[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(by.offsetWidth!==0){return [p](#jquery_8js_1a2335e57f79b6acfb6de59c235dc8a83e)(by, e, bw)}else{b.swap(by, a7, function(){bz=[p](#jquery_8js_1a2335e57f79b6acfb6de59c235dc8a83e)(by, e, bw)})}return bz}}, set:function(bw, bx){[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bc.test(bx)){bx=parseFloat(bx);[if`](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bx >=0)`{return bx+"px"}}else{return bx}}}})` 

#### `public  `[`if`](#jquery_8js_1a9db6d45a025ad692282fe23e69eeba43)`(!b.support. opacity)` 

#### `public  `[`b`](#jquery_8js_1a2fa551895933fae935a0a6b87282241d)`(function(){`[`if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(!b.support.reliableMarginRight){b.cssHooks.marginRight={get:function(bw, bv){var e;b.swap(bw,{display:"inline-block"}, function(){[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bv){e=[Z`](#jquery_8js_1adc18d83abfd9f87d396e8fd6b6ac0fe1)(bw,"margin-right","marginRight")}else{e=bw.style.marginRight}})`;return e}}}})` 

#### `public  `[`if`](#jquery_8js_1a30d3d2cd5b567c9f31b2aa30b9cb3bb8)`(av.defaultView &&av.defaultView. getComputedStyle)` 

#### `public  `[`if`](#jquery_8js_1a2c54bd8ed7482e89d19331ba61fe221c)`(av.documentElement. currentStyle)` 

#### `public function `[`p`](#jquery_8js_1a2335e57f79b6acfb6de59c235dc8a83e)`(by,bw,bv)` 

#### `public  `[`if`](#jquery_8js_1a42cbfadee2b4749e8f699ea8d745a0e4)`(b.expr &&b.expr. filters)` 

#### `public function `[`convertToId`](#search_8js_1a196a29bd5a5ee7cd5b485e0753a49e57)`(search)` 

#### `public function `[`getXPos`](#search_8js_1a76d24aea0009f892f8ccc31d941c0a2b)`(item)` 

#### `public function `[`getYPos`](#search_8js_1a8d7b405228661d7b6216b6925d2b8a69)`(item)` 

#### `public function `[`SearchBox`](#search_8js_1a52066106482f8136aa9e0ec859e8188f)`(name,resultsPath,inFrame,label)` 

#### `public function `[`SearchResults`](#search_8js_1a9189b9f7a32b6bc78240f40348f7fe03)`(name)` 

#### `public function `[`setKeyActions`](#search_8js_1a98192fa2929bb8e4b0a890a4909ab9b2)`(elem,action)` 

#### `public function `[`setClassAttr`](#search_8js_1a499422fc054a5278ae32801ec0082c56)`(elem,attr)` 

#### `public function `[`createResults`](#search_8js_1a6b2c651120de3ed1dcf0d85341d51895)`()` 

#### `public function `[`init_search`](#search_8js_1ae95ec7d5d450d0a8d6928a594798aaf4)`()` 

#### `public  `[`if`](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)`(! window)` 

#### `public function `[`show`](#svgpan_8js_1aa8d9f2083cafa2af98efafed94901079)`()` 

Show the graph in the middle of the view, scaled to fit

#### `public function `[`init`](#svgpan_8js_1a898016c74bec720a57cce798a2ed4ee2)`(evt)` 

Register handlers

# namespace `BGC::DataStructures::Generic` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`BGC::DataStructures::Generic::Bag`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_bag) | Implementation of bag data structure. Refer to [https://algs4.cs.princeton.edu/13stacks/](https://algs4.cs.princeton.edu/13stacks/) for notes on how it suspposed to function and how this class can be improved
`class `[`BGC::DataStructures::Generic::RingBuffer`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer) | Statically-sized ring buffer container.
`class `[`BGC::DataStructures::Generic::RingBufferEnum`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer_enum) | [RingBuffer](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_ring_buffer) Enumerator class to enable proper list navigation.
`struct `[`BGC::DataStructures::Generic::Node`](#struct_b_g_c_1_1_data_structures_1_1_generic_1_1_node) | [Generic](#namespace_b_g_c_1_1_data_structures_1_1_generic)[Node](#struct_b_g_c_1_1_data_structures_1_1_generic_1_1_node) for generating tree structure

# class `BGC::DataStructures::Generic::Bag` 

Implementation of bag data structure. Refer to [https://algs4.cs.princeton.edu/13stacks/](https://algs4.cs.princeton.edu/13stacks/) for notes on how it suspposed to function and how this class can be improved

{This class is okay but not perfect. My particular issue with it is that I cannot clone the templates given. Cloning the templates would be ideal because we can keep the clean list safe from outside damage through modification. Inherently the code is less safe with this data structure if the programmer is not paying attention and making sure to program in cloning after a Pull and also not modifying the passed in list.} 

#### Parameters
* `T`

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`Bag`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_bag_1a9f30d6800a20e470c9d5e91a85c85cfc)`(List< T > startingCleanList)` | Constructor method for bag with a list to build from
`public inline  `[`Bag`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_bag_1a2acadd083b923e08d5bbabab66bd6492)`(T[] startingCleanList)` | Constructor method for a bag with an array to build from
`public inline void `[`Add`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_bag_1af027787a3438a82559c9b230c8b3b4db)`(T element)` | Add element to the bag
`public inline void `[`AddToBoth`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_bag_1a74fe9150b37d5280160ddb0b60e94394)`(T element)` | add element to clean list and current bag
`public inline void `[`Reset`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_bag_1aaad99f592251ea3e692bc09a299bacda)`()` | Rese tbag to have entire clean list
`public inline T `[`Pull`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_bag_1a973ad83603b8b21066784f14e3696c69)`(bool autoReset)` | Pull from the bag and reset if autoreset is set to true else receive default value.
`public inline bool `[`IsEmpty`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_bag_1a4e9669d7074b3ae11330283c7feee630)`()` | Returns whether or not the bag is empty
`public inline void `[`EmptyBag`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_bag_1aa13f3e9b86dd9d3f28ef31ae2eec406d)`()` | Empty the cleanlist so the bag will be empty.

## Members

#### `public inline  `[`Bag`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_bag_1a9f30d6800a20e470c9d5e91a85c85cfc)`(List< T > startingCleanList)` 

Constructor method for bag with a list to build from

#### Parameters
* `startingCleanList`

#### `public inline  `[`Bag`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_bag_1a2acadd083b923e08d5bbabab66bd6492)`(T[] startingCleanList)` 

Constructor method for a bag with an array to build from

#### Parameters
* `startingCleanList`

#### `public inline void `[`Add`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_bag_1af027787a3438a82559c9b230c8b3b4db)`(T element)` 

Add element to the bag

#### Parameters
* `element`

#### `public inline void `[`AddToBoth`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_bag_1a74fe9150b37d5280160ddb0b60e94394)`(T element)` 

add element to clean list and current bag

#### Parameters
* `element`

#### `public inline void `[`Reset`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_bag_1aaad99f592251ea3e692bc09a299bacda)`()` 

Rese tbag to have entire clean list

#### `public inline T `[`Pull`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_bag_1a973ad83603b8b21066784f14e3696c69)`(bool autoReset)` 

Pull from the bag and reset if autoreset is set to true else receive default value.

#### Parameters
* `autoReset` 

#### Returns

#### `public inline bool `[`IsEmpty`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_bag_1a4e9669d7074b3ae11330283c7feee630)`()` 

Returns whether or not the bag is empty

#### Returns

#### `public inline void `[`EmptyBag`](#class_b_g_c_1_1_data_structures_1_1_generic_1_1_bag_1aa13f3e9b86dd9d3f28ef31ae2eec406d)`()` 

Empty the cleanlist so the bag will be empty.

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
`class `[`BGC::Extensions::GraphicExtensions`](#class_b_g_c_1_1_extensions_1_1_graphic_extensions) | Set of extensions to image that allow for easy modification of the image's color.
`class `[`BGC::Extensions::ListExtension`](#class_b_g_c_1_1_extensions_1_1_list_extension) | Set of extensions for a list for easier use of ILists
`class `[`BGC::Extensions::Vector2Extension`](#class_b_g_c_1_1_extensions_1_1_vector2_extension) | Set of extensions for unity data structure Vector2

# class `BGC::Extensions::ArrayExtensions` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGC::Extensions::GraphicExtensions` 

Set of extensions to image that allow for easy modification of the image's color.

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

# class `BGC::Extensions::Vector2Extension` 

Set of extensions for unity data structure Vector2

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# namespace `BGC::Utility` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`BGC::Utility::CoroutineUtility`](#class_b_g_c_1_1_utility_1_1_coroutine_utility) | 
`class `[`BGC::Utility::EmptyMonobehaviour`](#class_b_g_c_1_1_utility_1_1_empty_monobehaviour) | 
`class `[`BGC::Utility::EnumUtility`](#class_b_g_c_1_1_utility_1_1_enum_utility) | 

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

# class `BGC::Utility::EnumUtility` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# namespace `BGC::Utility::Math` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`BGC::Utility::Math::Combinatorics`](#class_b_g_c_1_1_utility_1_1_math_1_1_combinatorics) | 
`class `[`BGC::Utility::Math::GeneralMath`](#class_b_g_c_1_1_utility_1_1_math_1_1_general_math) | 
`class `[`BGC::Utility::Math::Probability`](#class_b_g_c_1_1_utility_1_1_math_1_1_probability) | 

# class `BGC::Utility::Math::Combinatorics` 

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

# class `ICollection` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `IEnumerator` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `MonoBehaviour` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

Generated by [Moxygen](https://sourcey.com/moxygen)