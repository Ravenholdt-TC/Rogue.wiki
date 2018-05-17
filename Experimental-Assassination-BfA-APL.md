```
# Executed before combat begins. Accepts non-harmful actions only.
actions.precombat=flask
actions.precombat+=/augmentation
actions.precombat+=/food
actions.precombat+=/snapshot_stats
actions.precombat+=/apply_poison
actions.precombat+=/stealth
actions.precombat+=/potion

# Executed every time the actor is available.
actions=variable,name=energy_regen_combined,value=energy.regen+poisoned_bleeds*7%(2*attack_haste)
actions+=/variable,name=energy_time_to_max_combined,value=energy.deficit%variable.energy_regen_combined
actions+=/call_action_list,name=cooldowns
actions+=/call_action_list,name=exsanguinate,if=talent.exsanguinate.enabled&cooldown.exsanguinate.remains<2
actions+=/pool_resource,if=energy<0.9*energy.max&talent.master_assassin.enabled&dot.garrote.remains>3&dot.rupture.remains>3&combo_points.deficit<=1&cooldown.vanish.remains<3
actions+=/pool_resource,if=energy<0.9*energy.max&talent.toxic_blade.enabled&cooldown.toxic_blade.up&!dot.rupture.refreshable&combo_points.deficit>=1&dot.garrote.ticking
actions+=/toxic_blade,if=!dot.rupture.refreshable&combo_points.deficit>=1&dot.garrote.ticking
actions+=/call_action_list,name=subterfuge_cycle,if=talent.subterfuge.enabled&dot.garrote.refreshable&dot.garrote.pmultiplier<=1&combo_points.deficit>=1&(stealthed.rogue|cooldown.vanish.up)
actions+=/call_action_list,name=nightstalker_cycle,if=talent.nightstalker.enabled&!talent.exsanguinate.enabled&dot.rupture.ticking&dot.rupture.refreshable&dot.rupture.pmultiplier<=1&!dot.rupture.exsanguinated&(cooldown.vanish.remains<5|buff.vanish.up)
actions+=/call_action_list,name=rupture_cycle,if=(dot.rupture.refreshable&dot.rupture.pmultiplier<=1)|dot.rupture.remains<2*tick_time
actions+=/call_action_list,name=envenom_cycle

actions.cooldowns=vendetta,if=dot.garrote.ticking&dot.rupture.ticking&energy.deficit>=30+(2+buff.blindside.up)*variable.energy_regen_combined
actions.cooldowns+=/marked_for_death,if=combo_points=0&(!buff.vanish.up&!buff.subterfuge.up)

actions.envenom_cycle=garrote,if=dot.garrote.refreshable&combo_points.deficit>=1&(pmultiplier<=1|dot.garrote.remains<tick_time)&(!exsanguinated|remains<=tick_time*2)
actions.envenom_cycle+=/vanish,if=talent.master_assassin.enabled&combo_points.deficit<=1
actions.envenom_cycle+=/blindside,if=combo_points.deficit>=1
actions.envenom_cycle+=/mutilate,if=combo_points.deficit>=2
actions.envenom_cycle+=/envenom,if=combo_points.deficit<=1&dot.rupture.remains>4&(variable.energy_time_to_max_combined<(2+buff.blindside.up)|dot.garrote.remains<2|cooldown.vendetta.remains<2|(debuff.vendetta.up&debuff.vendetta.remains<3)|(talent.elaborate_planning.enabled&buff.elaborate_planning.remains<0.2)|buff.master_assassin.remains>0)|debuff.toxic_blade.up

actions.exsanguinate=garrote,if=dot.garrote.refreshable&combo_points.deficit>=1|combo_points.deficit=1|prev_gcd.1.rupture
actions.exsanguinate+=/vanish,if=combo_points=combo_points.max&dot.rupture.ticking
actions.exsanguinate+=/rupture,if=combo_points=combo_points.max|(combo_points>=3&time<10&!ticking)
actions.exsanguinate+=/exsanguinate,if=dot.rupture.remains>4+4*cp_max_spend&dot.garrote.remains>15
actions.exsanguinate+=/blindside
actions.exsanguinate+=/mutilate
actions.exsanguinate+=/envenom,if=combo_points.deficit<=1&cooldown.exsanguinate.remains>10&(variable.energy_time_to_max_combined<(2+buff.blindside.up)|dot.garrote.remains<2|cooldown.vendetta.remains<2|(debuff.vendetta.up&debuff.vendetta.remains<3)|(talent.elaborate_planning.enabled&buff.elaborate_planning.remains<0.2)|buff.master_assassin.remains>0)|debuff.toxic_blade.up

actions.nightstalker_cycle=garrote,if=dot.garrote.refreshable&combo_points.deficit>=1
actions.nightstalker_cycle+=/vanish,if=combo_points=combo_points.max&energy>=25
actions.nightstalker_cycle+=/rupture,if=combo_points=combo_points.max
actions.nightstalker_cycle+=/blindside,if=combo_points.deficit>=1
actions.nightstalker_cycle+=/mutilate,if=combo_points.deficit>=1

actions.rupture_cycle=garrote,if=dot.garrote.refreshable&combo_points.deficit>=1&(pmultiplier<=1|dot.garrote.remains<tick_time)&(!exsanguinated|remains<=tick_time*2)
actions.rupture_cycle+=/rupture,if=combo_points.deficit<=1&(pmultiplier<=1|remains<=tick_time)&(!exsanguinated|remains<=tick_time*2)
actions.rupture_cycle+=/blindside,if=combo_points.deficit>=1
actions.rupture_cycle+=/mutilate,if=combo_points.deficit>=2

actions.subterfuge_cycle=vanish,if=energy>=45&!stealthed.rogue
actions.subterfuge_cycle+=/garrote

#################################################
# Gear and stats for 120 level character can be found below
main_hand=8.0_raid__uldir__boss_6__agi_dagger,id=160684,ilevel=330
off_hand=8.0_raid__uldir__boss_6__agi_dagger,id=160684,ilevel=330

# Gear Summary
# gear_ilvl=330.00
gear_agility=3375
gear_stamina=296
gear_crit_rating=657
gear_haste_rating=710
gear_mastery_rating=883
gear_versatility_rating=733