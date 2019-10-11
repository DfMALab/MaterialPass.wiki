# [IfcMaterialResource](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/content.htm)

The schema `IfcMaterialResource` contains the types and entities that are used to define materials (substances, of which products are made of). Materials are defined generically.

Material definitions are distinguished by how they apply to elements or element types and by their components (layers, profiles, parts).

Material designation can be made for standard element occurrences to support a limited range of their parametric representation using
1. a structured set of material layers `IfcMaterialLayerSetUsage` and how the layers relate to the reference axis or plane,
2. a structured set of material profiles `IfcMaterialProfileSetUsage` and how the profiles relate to the reference axis.

Material designation can be made for element occurrences or element types without applying a parametric meaning using
1. a set of material layers (with a specified configuration by sequence and thickness of material layers) `IfcMaterialLayerSet`, or
2. a set of material profiles (with a specified configuration by positioning and outline profile of material profiles) `IfcMaterialProfileSet`, or
3. a set of materials (without a specified configuration or structure) `IfcMaterialConstituentSet`, or
4. as fallback by a single material `IfcMaterial` (including composite materials),
These options are exposed for association with `IfcElement` or `IfcElementType` and their subtypes through a select type `IfcMaterialSelect`. The association is realized by the objectified relationship `IfcRelAssociatesMaterial`, accessible by the inverse relationship _AssociatedTo_. Some associations to specific material entities may be restricted as not being appropriate within the specialized element or element type definitions.

The following material properties and information sets can be assigned to an `IfcMaterialDefinition`, or only to a single `IfcMaterial`.
* Material properties;
* Material classification and material library reference;
* Material presentation in shape models (e.g. by color, hatching, rendering);
* Relation to the ingredients of a material composite.

> [IfcCardinalPointReference](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/lexical/ifclayersetdirectionenum.htm)

> [IfcDirectionSenseEnum](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/lexical/ifcdirectionsenseenum.htm)

> [IfcLayerSetDirectionEnum](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/lexical/ifclayersetdirectionenum.htm)

## [IfcMaterialSelect](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/lexical/ifcmaterialselect.htm)

`IfcMaterialSelect` provides selection of either a material definition or a material usage definition that can be assigned to an element, a resource or another entity within this specification

* IfcMaterialDefinition
  * IfcMaterial
  * IfcMaterialLayer
  * IfcMaterialLayerSet
  * IfcMaterialProfile
  * IfcMaterialProfileSet
  * IfcMaterialConstituent
  * IfcMaterialConstituentSet
* IfcMaterialUsageDefinition
  * IfcMaterialLayerSetUsage
  * IfcMaterialProfileSetUsage
* IfcMaterialList

## [IfcMaterialDefinition](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/link/ifcmaterialdefinition.htm)

`IfcMaterialDefinition` is a general supertype for all material related information items in IFC that have common material related properties that may include association of material with some shape parameters or assignments to identified parts of a component.

There are three ways of assigning materials to a single component or multiple components; they are characterized as:
* by layer - assigning a material to a layer with constant thickness
* by profile - assigning a material to a profile with a constant of varying shape along an extrusion
* by constituents - assigning a material to an identified part of a component shape; the identification is by a keyword rather than by a shape parameter

Each instantiable subtype of `IfcMaterialDefinition` may have material properties assigned, or have an external classification of its definition. It can be assigned to either a subtype of `IfcElement`, or a subtype of `IfcElementType` by using the objectified relationship `IfcRelAssociatesMaterial`.

`IfcMaterialDefinition`|--> [`IfcMaterial`](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/lexical/ifcmaterial.htm), [`IfcMaterialConstituent`](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/lexical/ifcmaterialconstituent.htm), [`IfcMaterialConstituentSet`](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/lexical/ifcmaterialconstituentset.htm), [`IfcMaterialLayer`](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/lexical/ifcmateriallayer.htm), [`IfcMaterialLayerSet`](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/lexical/ifcmateriallayerset.htm), [`IfcMaterialProfile`](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/lexical/ifcmaterialprofile.htm), [`IfcMaterialProfileSet`](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/lexical/ifcmaterialprofileset.htm)

> [**IfcMaterialList**](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/lexical/ifcmateriallist.htm)

> [**IfcMaterialProperties**](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/lexical/ifcmaterialproperties.htm)

> [**IfcMaterialRelationship**](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/lexical/ifcmaterialrelationship.htm)

> [**IfcMaterialClassificationRelationship**](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/lexical/ifcmaterialclassificationrelationship.htm)

> [**IfcMaterialUsageDefinition**](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/lexical/ifcmaterialusagedefinition.htm)

> [**IfcMlsTotalThickness**](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/lexical/ifcmlstotalthickness.htm)

### [IfcMaterial](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/lexical/ifcmaterial.htm)

`IfcMaterial` is a homogeneous or inhomogeneous substance that can be used to form elements (physical products or their components).

`IfcMaterial` is the basic entity for material designation and definition; this includes identification by name and classification (via reference to an external classification), as well as association of material properties (isotropic or anisotropic) defined by (subtypes of) `IfcMaterialProperties`. An instance of `IfcMaterial` may be associated to an element or element type using the `IfcRelAssociatesMaterial` relationship. The assignment might either be direct as a single material information, or via
* a material layer set
* a material profile set
* a material constituent set

An `IfcMaterial` may also have presentation information associated. Such presentation information is provided by `IfcMaterialDefinitionRepresentation`, associating curve styles, hatching definitions or surface colouring/rendering information to a material.

### [IfcMaterialConstituent](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/lexical/ifcmaterialconstituent.htm)

`IfcMaterialConstituent` is a single and identifiable part of an element which is constructed of a number of part (one or more) each having an individual material. The association of the material constituent to the part is provided by a keyword as value of the Name attribute. In order to identify and distinguish the part of the shape representation to which the material constituent applies the `IfcProductDefinitionShape` of the element has to include instances of `IfcShapeAspect`, using the same keyword for their Name attribute.

### [IfcMaterialConstituentSet](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/lexical/ifcmaterialconstituentset.htm)

`IfcMaterialConstituentSet` is a collection of individual material constituents, each assigning a material to a part of an element. The parts are only identified by a keyword (as opposed to an `IfcMaterialLayerSet` or `IfcMaterialProfileSet` where each part has an individual shape parameter (layer thickness or layer profile)).

### [IfcMaterialLayer](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/lexical/ifcmateriallayer.htm)

`IfcMaterialLayer` is a single and identifiable part of an element which is constructed of a number of layers (one or more). Each `IfcMaterialLayer` has a constant thickness and is located relative to the referencing `IfcMaterialLayerSet` along the material layer set base (MlsBase).

Air gaps within a material layer set are represented as an `IfcMaterialLayer` with the attribute _IsVentilated_ having the value TRUE or UNKNOWN. **Such air gaps shall be interpreted as voids (not having a material). ?**

The `IfcMaterialLayer` may have a material layer name which may differ from the `IfcMaterial` name referenced.

> [**IfcMaterialLayerWithOffsets**](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/lexical/ifcmateriallayerwithoffsets.htm)

### [IfcMaterialLayerSet](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/lexical/ifcmateriallayerset.htm)

The `IfcMaterialLayerSet` is a designation by which materials of an element constructed of a number of material layers is known and through which the relative positioning of individual layers can be expressed.

The Material Layer Set Base (MlsBase) describes the imaginary axis along which the material layers are positioned.
* In case of assigning the `IfcMaterialLayerSet` directly to an element or element type, the individual layers are stacked according to their position within the list of MaterialLayers without providing information on how to spatially relate the material layer information to the shape representation of the element or element type.
* In case of assigning the `IfcMaterialLayerSet` through an `IfcMaterialLayerSetUsage` to an element, the MlsBase is positioned along the reference axis or reference plane of the element. An offset from the reference axis or plane to MlsBase is supported by `IfcMaterialLayerSetUsage` which combines layers and an offset. Offsets from element edges are supported by the subtype `IfcMaterialLayerWithOffsets`. The positive _LayerSetDirection_ (MlsDirection) describes the direction by which the individual material layers are stacked. The `IfcMaterialLayer`'s are stacked with no gap. Gaps within a material layer set are expressed as layers by themselves.

![Material layer set](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/figures/ifcmateriallayerset-01.png)

> [**IfcMaterialLayerSetUsage**](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/lexical/ifcmateriallayersetusage.htm)

### [IfcMaterialProfile](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/lexical/ifcmaterialprofile.htm)

`IfcMaterialProfile` is a single and identifiable cross section of an element which is constructed of a number of profiles (one or more).

> [**IfcMaterialProfileWithOffsets**](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/lexical/ifcmaterialprofilewithoffsets.htm)

### [IfcMaterialProfileSet](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/lexical/ifcmaterialprofileset.htm)

The `IfcMaterialProfileSet` is a designation by which individual material(s) of a prismatic element (for example, beam or column) constructed of a single or multiple material profiles is known.

> [**IfcMaterialProfileSetUsage**](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/lexical/ifcmaterialprofilesetusage.htm)

> [**IfcMaterialProfileSetUsageTapering**](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/lexical/ifcmaterialprofilesetusagetapering.htm)

## Property Sets

> [Pset_MaterialCombustion](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/pset/pset_materialcombustion.htm)

> [Pset_MaterialCommon](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/pset/pset_materialcommon.htm)

> [Pset_MaterialConcrete](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/pset/pset_materialconcrete.htm)  

> [Pset_MaterialEnergy](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/pset/pset_materialenergy.htm)

> [Pset_MaterialFuel](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/pset/pset_materialfuel.htm)

> [Pset_MaterialHygroscopic](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/pset/pset_materialhygroscopic.htm)

> [Pset_MaterialMechanical](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/pset/pset_materialmechanical.htm)

> [Pset_MaterialOptical](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/pset/pset_materialoptical.htm)

> [Pset_MaterialSteel](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/pset/pset_materialsteel.htm)

> [Pset_MaterialThermal](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/pset/pset_materialthermal.htm)

> [Pset_MaterialWater](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/pset/pset_materialwater.htm)

> [Pset_MaterialWood](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/pset/pset_materialwood.htm)

> [Pset_MaterialWoodBasedBeam](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/pset/pset_materialwoodbasedbeam.htm)

> [Pset_MaterialWoodBasedPanel](http://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcmaterialresource/pset/pset_materialwoodbasedpanel.htm)

***

# Covering

## [IfcCovering](https://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/link/ifccovering.htm)

A covering is an element which covers some part of another element and is fully dependent on that other element. The `IfcCovering` defines the occurrence of a covering type, that (if given) is expressed by the `IfcCoveringType`.

Coverings are elements with relationships to the covered element and the space on the other side, they may contain openings, assigned by `IfcRelVoidsElement`, material information, assigned by `IfcRelAssociatesMaterial`, and others.

Coverings can be assigned to
* a space represented by `IfcSpace`
  * using the inverse relationship _CoversSpaces_ pointing to `IfcRelCoversSpaces`. The space is then accessible via `IfcRelCoversSpaces.RelatedSpace`. It defines to which space a covering is facing towards.
* a space boundary represented by `IfcRelSpaceBoundary`
  * using the inverse relationship _ProvidesBoundaries_ pointing to `IfcRelSpaceBoundary`. The space is then accessible via `IfcRelSpaceBoundary.RelatingSpace`.
* a building element represented by `IfcBuildingElement`
  * using the inverse relationship _Covers_ pointing to `IfcRelCoversBldgElements`. The building element is then accessible via `IfcRelCoversBldgElements.RelatingBuildingElement`.

The following guideline shall apply:
* (default) if the space has coverings that may not have their own shape representation and no defined relationships to the building elements they cover, then the `IfcCovering` shall be assigned to `IfcSpace` using the `IfcRelCoversSpaces` relationship,
* if the space has coverings that have an own shape representation and the space has defined space boundaries, then the covering, which relates to that space, shall be contained in the space using `IfcRelContainedInSpatialStructure`. It may be assigned to the space boundaries using the `IfcRelSpaceBoundary`.
* if the covering does not relate to a space, then the covering should be assigned to the building element or a distribution element using the `IfcRelCoversBldgElements` relationship.

> [**IfcCoveringType**](https://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcsharedbldgelements/lexical/ifccoveringtype.htm)

## Property Sets

> [Pset_CoveringCommon](https://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcsharedbldgelements/pset/pset_coveringcommon.htm)

> [Pset_EnvironmentalImpactIndicators](https://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcproductextension/pset/pset_environmentalimpactindicators.htm)

> [Pset_EnvironmentalImpactValues](https://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcproductextension/pset/pset_environmentalimpactvalues.htm)

> [Pset_Condition](https://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcsharedfacilitieselements/pset/pset_condition.htm)

> [Pset_ManufacturerOccurrence](https://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcsharedfacilitieselements/pset/pset_manufactureroccurrence.htm)

> [Pset_ManufacturerTypeInformation](https://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcsharedfacilitieselements/pset/pset_manufacturertypeinformation.htm)

> [Pset_ServiceLife](https://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcsharedfacilitieselements/pset/pset_servicelife.htm)

> [Pset_Warranty](https://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcsharedfacilitieselements/pset/pset_warranty.htm)

## Quantity Sets

> [Qto_CoveringBaseQuantities](https://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/schema/ifcsharedbldgelements/qset/qto_coveringbasequantities.htm)

***

# Finish

## [IfcSurfaceFeature](https://standards.buildingsmart.org/IFC/RELEASE/IFC4_1/FINAL/HTML/schema/ifcstructuralelementsdomain/lexical/ifcsurfacefeature.htm)

A surface feature is a modification at (onto, or into) of the surface of an element. Parts of the surface of the entire surface may be affected. The volume and mass of the element may be increased, remain unchanged, or be decreased by the surface feature, depending on manufacturing technology. However, any increase or decrease of volume is small compared to the total volume of the element.

The standard use of instances of `IfcSurfaceFeature` is as a part of element type objects (instances of subtypes of `IfcElementType`). The part–whole relationship is established by an aggregation relationship object, expressing the decomposition of an element type into one or more additive elements (element parts) and zero or more feature elements.

### Containment Use Definition:
Surface features shall have no spatial containment relationship to the spatial structure since they are dependent on element types without spatial containment relationships or on an element occurrence with own spatial containment relationship
* The `SELF\IfcElement.ContainedInStructure` relationship shall be NIL.

### Geometry use definition:
The geometric representation of `IfcSurfaceFeatureElement` is given by the `IfcProductDefinitionShape`, allowing multiple geometric representation.

**Local Placement**

The local placement for `IfcSurfaceFeatureElement` is defined in its supertype `IfcProduct`. It is defined by the `IfcLocalPlacement`, which defines the local coordinate system that is referenced by all geometric representations.
* In case of features which are part of an element type, absolute placement into the type object's implied coordinate system shall be used.
* In case of features which are voiding an element occurrence, the _PlacementRelTo_ relationship of IfcLocalPlacement shall point to the local placement of the respective element.

**Shape representation**

Different shape representations may be used, depending on the nature of the feature and information requirements:

* Symbolic representation, such as the two-dimensional bounding box of a tag.
* A geometric set representing the geometric items of a mark.
* Surface representations of treated parts of the element surface by means of `IfcShellBasedSurfaceModel`. The faces within the surface model may be included into a B-Rep model within a representation map of the parent element type.

Higher-level parameters (geometric and non-geometric) may be provided by property sets based on local agreements.

## Property Sets

> [Pset_EnvironmentalImpactIndicators](https://standards.buildingsmart.org/IFC/RELEASE/IFC4_1/FINAL/HTML/schema/ifcproductextension/pset/pset_environmentalimpactindicators.htm)

> [Pset_EnvironmentalImpactValues](https://standards.buildingsmart.org/IFC/RELEASE/IFC4_1/FINAL/HTML/schema/ifcproductextension/pset/pset_environmentalimpactvalues.htm)

> [Pset_Condition](https://standards.buildingsmart.org/IFC/RELEASE/IFC4_1/FINAL/HTML/schema/ifcsharedfacilitieselements/pset/pset_condition.htm)

> [Pset_ManufacturerOccurrence](https://standards.buildingsmart.org/IFC/RELEASE/IFC4_1/FINAL/HTML/schema/ifcsharedfacilitieselements/pset/pset_manufactureroccurrence.htm)

> [Pset_ManufacturerTypeInformation](https://standards.buildingsmart.org/IFC/RELEASE/IFC4_1/FINAL/HTML/schema/ifcsharedfacilitieselements/pset/pset_manufacturertypeinformation.htm)

> [Pset_ServiceLife](https://standards.buildingsmart.org/IFC/RELEASE/IFC4_1/FINAL/HTML/schema/ifcsharedfacilitieselements/pset/pset_servicelife.htm)

> [Pset_Warranty](https://standards.buildingsmart.org/IFC/RELEASE/IFC4_1/FINAL/HTML/schema/ifcsharedfacilitieselements/pset/pset_warranty.htm)