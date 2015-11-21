Level Lesser:
    Can only be killed with stone katana or higher.
    Health: 15.0 Hearts
    Speed: 120%
    Attack Damage: 2.0 Hearts
    Min Coins Dropped: 5
    Max Coins Dropped: 20
    Drops:
      - Catalyst Item (Not Implemented Yet)
      - Item 1
      - Item 2

Level Greater:
    Can only be killed with iron katana or higher.
    Health: 22.5 Hearts
    Speed: 130%
    Attack Damage: 4.0 Hearts
    Min Coins Dropped: 10
    Max Coins Dropped: 40
    Drops:
      - Catalyst Item (Not Implemented Yet)
      - Item 1
      - Item 2

Level Elite:
    Can only be killed with bronze shortsword or higher.
    Health: 30.0 Hearts
    Speed: 140%
    Attack Damage: 6.0 Hearts
    Min Coins Dropped: 25
    Max Coins Dropped: 65
    Drops:
      - Catalyst Item (Not Implemented Yet)
      - Item 1
      - Item 2


case BRUTAL:
    defense = new MobComponentDefense(17);
    setMaxHealth(60);
    modifySpeed(1.5);
    this.setAttack(16.0);
    this.addDrop("civ:catalyst_4", 0.05);
    this.addDrop("civ:material_1", 0.25);
    this.addDrop("civ:material_2", 0.25);
    this.addDrop("civ:material_3", 0.25);
    this.coinDrop(40, 80);