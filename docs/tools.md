# Tool reference

- **Editor and actors**: `get_actors_in_level`, `find_actors_by_name`, `spawn_actor`, `spawn_blueprint_actor`, `delete_actor`, `set_actor_transform`, `get_actor_properties`, `set_actor_property`, `focus_viewport`, `duplicate_level`
- **Blueprint assets**: `create_blueprint`, `add_component_to_blueprint`, `set_component_property`, `set_static_mesh_properties`, `set_physics_properties`, `set_blueprint_property`, `set_pawn_properties`, `compile_blueprint`
- **Blueprint graph**: `add_blueprint_event_node`, `add_blueprint_input_action_node`, `add_blueprint_function_node`, `add_blueprint_variable`, `add_blueprint_get_self_component_reference`, `add_blueprint_self_reference`, `connect_blueprint_nodes`, `find_blueprint_nodes`, `get_blueprint_node_details`, `delete_blueprint_node`
- **Graph layout**: `get_blueprint_graph`, `format_blueprint_graph`
- **UMG widgets**: `create_umg_widget_blueprint`, `add_text_block_to_widget`, `add_button_to_widget`, `add_image_to_widget`, `list_widget_blueprints`, `get_widget_tree`, `add_widget_to_widget`, `bind_widget_event`, `set_text_block_binding`, `add_widget_to_viewport`
- **Materials**: `create_material`, `create_material_instance`, `get_material_graph`, `list_material_parameters`, `add_material_expression`, `set_material_expression_property`, `delete_material_expression`, `connect_material_expressions`, `disconnect_material_expressions`, `connect_material_property`, `disconnect_material_property`, `set_material_settings`, `add_material_comment`, `format_material_graph`, `set_material_instance_parameter`, `get_material_instance_parameters`, `add_vector_parameter`, `set_material_on_component`
- **Project and assets**: `create_input_mapping`; over raw TCP also `create_data_table`, `add_row`, `read_row`, `set_asset_property`
- **Debug**: `get_output_log`

Further tools cover function/macro graphs (`list_blueprint_graphs`, `create_blueprint_graph`), single-wire removal, node properties, pin defaults, compiler diagnostics, deferred saves (no rollback or atomic multi-asset commit), PIE start/stop/state, viewport screenshots and dynamic material instances. `compile_project` only triggers optional Live Coding.

## Layout

Nodes created without a position are placed automatically, and `compile_blueprint` formats this session's generated nodes. `format_blueprint_graph` (explicit `node_ids` or `whole_graph=true`) tidies existing graphs; it moves nodes only and keeps connections, cycles and shared nodes. For UMG, agree on a sketch or textual layout first.

Details (Chinese): [Blueprint and runtime tools](blueprint-runtime-tools.md), [material editing and layout](material-editing.md).
