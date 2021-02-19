# betree

ai行为树代码,可以配合ue蓝图生成go代码,目前excel也能配置出ai行为树

        this.Sequence.Init()

	condition := betree.Condition{}

	aciton := betree.Action{}

	//攻击

	atk := &betree.Selector{}

	atk.AddChild("1_CheckCD", &AICondition{condition, func() bool {

		if this.mObj.GetTarget() == nil{

			return false

		}


		if this.mObj.GetSpell().IsSpellRunning(){

			return false

		}


		if !this.mObj.GetSkillTable().IsDefaultValid(){

			return false

		}


		// 检查CD

		if this.mObj.GetCooldownTable().GetCooldown(this.mObj.GetSkillTable().m_DefaultSkill.m_SkillData.GetCDGroup()) != 0 {

			return false

		}


		return true

	}})

编辑器也是生成代码，再onexec实现自己的代码，go的闭包，我感觉，手写闭包代码问题不大

# other

filemonitor为监控文件改变，动态加配配置

simpletimer简单定时器

statematchine为ai状态机

