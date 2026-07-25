# ============================================================
# GÉNÉRATION D'ÉTIQUETTES — SALE ORDER (Odoo 18)
# Version 2 — deux correctifs :
#   [FIX 1] Recherche de nomenclature consciente de la société
#           (utilise mrp.bom._bom_find avec company_id du devis)
#   [FIX 2] Sémantique correcte des filtres "Appliquer aux variantes"
#           OU à l'intérieur d'un même attribut, ET entre attributs
# ============================================================


# ============================================================
# SOUS-FONCTION 1 : trouver les lignes du lot
# ============================================================

def _sorted_lines(order):
    return order.order_line.sorted(lambda l: (l.sequence, l.id))

def _reverse_sorted_lines(order):
    return order.order_line.sorted(lambda l: (-l.sequence, -l.id))

def _is_product_line(line):
    return not line.display_type and line.product_id

def _get_batch_lines(order):
    lines = _sorted_lines(order)
    checked_lines = lines.filtered(lambda l: l.x_studio_inclus)

    if len(checked_lines) > 2:
        return {
            'status': 'error',
            'message': "Trop de lignes cochées : maximum 2."
        }

    # CAS 1 : une seule ligne cochée
    if len(checked_lines) == 1:
        start_line = checked_lines[0]
        start_found = False
        batch = env['sale.order.line']

        for line in lines:
            if line.id == start_line.id:
                start_found = True
            if start_found:
                if line.display_type == 'line_note' and line.id != start_line.id:
                    break
                if _is_product_line(line):
                    batch |= line

        return {
            'status': 'ok',
            'lines': batch.sorted(lambda l: (l.sequence, l.id))
        }

    # CAS 2 : deux lignes cochées
    if len(checked_lines) == 2:
        checked_sorted = checked_lines.sorted(lambda l: (l.sequence, l.id))
        first_checked = checked_sorted[0]
        second_checked = checked_sorted[1]

        batch = env['sale.order.line']
        in_range = False

        for line in lines:
            if line.id == first_checked.id:
                in_range = True
            if in_range and _is_product_line(line):
                batch |= line
            if line.id == second_checked.id:
                break

        return {
            'status': 'ok',
            'lines': batch.sorted(lambda l: (l.sequence, l.id))
        }

    # CAS 3 : aucune ligne cochée
    reverse_lines = _reverse_sorted_lines(order)
    batch = env['sale.order.line']
    product_found = False

    for line in reverse_lines:
        if not product_found:
            if _is_product_line(line):
                batch |= line
                product_found = True
            continue
        if line.display_type == 'line_note':
            break
        if _is_product_line(line):
            batch |= line

    return {
        'status': 'ok',
        'lines': batch.sorted(lambda l: (l.sequence, l.id))
    }


# ============================================================
# SOUS-FONCTION 2 : déterminer les caractéristiques du groupe
# ============================================================

ASSEMBLAGE_PRODUCT_ID = 4560
FINITIONS = ['BK', 'SL', 'SG', 'WH', 'GR']

def _lower(txt):
    return (txt or '').lower().strip()

def _code(prod):
    return (prod.default_code or '').strip()

def _name(prod):
    return (prod.display_name or prod.name or '').strip()

def _contains(txt, needle):
    return needle in _lower(txt)

def _get_sous_categorie(prod):
    if 'x_studio_sous_categorie' in prod._fields:
        return (prod.x_studio_sous_categorie or '').lower().strip()
    return ''

def _is_embout(prod):
    return _get_sous_categorie(prod) == 'bouchon'

def _is_moulure(prod):
    return _get_sous_categorie(prod) in ['moulure simple', 'moulure et diffuseur', 'moulure complète']

def _is_diffuseur(prod):
    return _get_sous_categorie(prod) == 'diffuseur'

def _is_fil(prod):
    return _get_sous_categorie(prod) == 'fil'

def _is_led(prod):
    return _get_sous_categorie(prod) == 'ruban'

def _is_driver(prod):
    return _get_sous_categorie(prod) == 'transformateur'

def _is_assy(prod):
    return _get_sous_categorie(prod) == 'assemblage'

def _is_wago(prod):
    return _contains(_code(prod), 'wago') or _contains(_name(prod), 'wago')

def _is_sortie_speciale(prod):
    """Sorties de type connecteur/diviseur DUPONT (DIV-DUPONT-3/6, CON-DUPONT-FEM, ...)."""
    code = _lower(_code(prod))
    name = _lower(_name(prod))
    if 'div-dupont' in code or 'div-dupont' in name:
        return True
    if 'dupont-fem' in code or 'dupont-fem' in name:
        return True
    return False

def _is_cord(prod):
    return _contains(_code(prod), 'cord') or _contains(_name(prod), 'cord')

def _extract_moulure_reduced(std_code, sous_cat=''):
    code = (std_code or '').strip()
    if not code:
        return ''

    parts = code.split('-')
    after_moul = False
    base_part = ''
    finish_part = ''
    temp_part = ''

    for p in parts:
        token = (p or '').strip()
        if token == 'MOUL':
            after_moul = True
            continue
        if after_moul and not base_part:
            base_part = token
            continue
        if token in FINITIONS:
            finish_part = token
            continue
        if len(token) >= 3 and token.endswith('K'):
            is_temp = True
            for c in token[:-1]:
                if c not in '0123456789':
                    is_temp = False
                    break
            if is_temp:
                temp_part = token

    if sous_cat == 'moulure complète':
        if base_part and finish_part and temp_part:
            return base_part + '-' + finish_part + '-' + temp_part
        if base_part and finish_part:
            return base_part + '-' + finish_part
        if base_part:
            return base_part
    else:
        if base_part and finish_part:
            return base_part + '-' + finish_part
        if base_part:
            return base_part

    return code

def _extract_moulure_base(std_code):
    code = (std_code or '').strip()
    if not code:
        return ''
    parts = code.split('-')
    for i, token in enumerate(parts):
        if token == 'MOUL' and i + 1 < len(parts):
            return parts[i + 1].strip()
    return ''

def _build_imaginary_diffuseur_code_from_moulure(std_code, diff_reduced):
    base = _extract_moulure_base(std_code)
    diff = (diff_reduced or '').strip().upper()
    if not base or not diff:
        return ''
    return 'FLEX-DIF-' + base + '-' + diff

def _extract_diffuseur_reduced(prod):
    code_txt = _lower(_code(prod))
    name_txt = _lower(_name(prod))
    sous_cat = _get_sous_categorie(prod)

    if sous_cat in ['moulure et diffuseur', 'moulure complète']:
        # Chercher uniquement dans le nom
        if 'frost' in name_txt or 'givré' in name_txt or 'givre' in name_txt:
            return 'FROST'
        if 'focus' in name_txt:
            return 'FOCUS'
        if 'opa' in name_txt or 'opalin' in name_txt:
            return 'OPA'
        if 'noire' in name_txt or 'noir' in name_txt:
            return 'BK'
        return ''
    else:
        # Produit diffuseur seul → chercher dans le code
        if 'frost' in code_txt:
            return 'FROST'
        if 'focus' in code_txt:
            return 'FOCUS'
        if 'opa' in code_txt:
            return 'OPA'
        if 'bk' in code_txt:
            return 'BK'
        return ''

def _apply_moulure_and_virtual_diffuseur(prod, group_data):
    std_code = _code(prod)
    sous_cat = _get_sous_categorie(prod)
    group_data['code_moulure_standard'] = std_code
    group_data['code_moulure_reduit'] = _extract_moulure_reduced(std_code, sous_cat)

    if not group_data['code_diffuseur_standard']:
        diff_reduced = _extract_diffuseur_reduced(prod)
        if diff_reduced:
            group_data['code_diffuseur_reduit'] = diff_reduced
            group_data['code_diffuseur_standard'] = _build_imaginary_diffuseur_code_from_moulure(
                std_code, diff_reduced
            )

def _extract_fil_reduced(std_code):
    code = (std_code or '').strip()
    if code.startswith('FIL-'):
        return code[4:]
    return code

def _extract_led_reduced(std_code):
    code = (std_code or '').strip()
    if code.startswith('FLEX-'):
        return code[5:]
    return code


# ============================================================
# LECTURE DES OPTIONS DEPUIS LA LIGNE DE DEVIS
# ============================================================

def _append_option(options, attribute_name, value_name):
    options.append({
        'attribute': attribute_name or '',
        'value': value_name or '',
    })

def _get_line_selected_options(line):
    options = []
    value_ids = []

    for ptav in line.product_template_attribute_value_ids:
        attribute_name = ''
        value_name = ''
        if ptav.attribute_line_id and ptav.attribute_line_id.attribute_id:
            attribute_name = ptav.attribute_line_id.attribute_id.name or ''
        elif ptav.product_attribute_value_id and ptav.product_attribute_value_id.attribute_id:
            attribute_name = ptav.product_attribute_value_id.attribute_id.name or ''
        if ptav.product_attribute_value_id:
            value_name = ptav.product_attribute_value_id.name or ''
        else:
            value_name = ptav.name or ''
        _append_option(options, attribute_name, value_name)
        value_ids.append(ptav.id)

    for pav in line.product_no_variant_attribute_value_ids:
        attribute_name = ''
        value_name = ''
        if pav.attribute_id:
            attribute_name = pav.attribute_id.name or ''
        value_name = pav.name or ''
        _append_option(options, attribute_name, value_name)
        value_ids.append(pav.id)

    return {
        'options': options,
        'value_ids': value_ids,
    }

def _find_option_value(options, search_label):
    search_txt = _lower(search_label)
    for opt in options:
        attr = _lower(opt['attribute'])
        val = opt['value'] or ''
        if search_txt in attr:
            return val
    return ''

def _find_option_value_multi(options, labels):
    for label in labels:
        val = _find_option_value(options, label)
        if val:
            return val
    return ''

def _get_assemblage_value(options):
    val = _find_option_value_multi(options, ['assemblage', 'assembly'])
    low = _lower(val)
    if low in ['oui', 'yes', 'true', '1', 'assemblage', 'assembly']:
        return 'Oui'
    if low in ['non', 'no', 'false', '0', 'kit']:
        return 'Non'
    return ''


# ============================================================
# [FIX 1] RECHERCHE DE NOMENCLATURE CONSCIENTE DE LA SOCIÉTÉ
# ============================================================

def _bom_for_product_fallback(prod, company):
    """
    Filet de sécurité si _bom_find n'est pas disponible.
    Contrairement à l'ancienne version :
      - filtre explicitement sur la société (ou les BoM partagées)
      - ordre explicite 'sequence, id' => comportement déterministe
    """
    company_ids = [False]
    if company:
        company_ids.append(company.id)

    # 1) BoM spécifique à la variante
    bom = env['mrp.bom'].search([
        ('product_id', '=', prod.id),
        ('company_id', 'in', company_ids),
    ], order='sequence, id', limit=1)
    if bom:
        return bom

    # 2) BoM du template
    return env['mrp.bom'].search([
        ('product_tmpl_id', '=', prod.product_tmpl_id.id),
        ('product_id', '=', False),
        ('company_id', 'in', company_ids),
    ], order='sequence, id', limit=1)

def _bom_for_product(prod, company=False):
    """
    Utilise la méthode native Odoo _bom_find : elle gère correctement
    la société, la priorité variante > template, la séquence et l'archivage.
    """
    company_id = company and company.id or False
    try:
        boms = env['mrp.bom']._bom_find(prod, company_id=company_id)
        bom = boms.get(prod)
        if bom:
            return bom
        return env['mrp.bom']
    except Exception:
        return _bom_for_product_fallback(prod, company)

def _count_boms_for_product(prod, company=False):
    """Détection d'un doublon de nomenclature (alerte de diagnostic)."""
    company_ids = [False]
    if company:
        company_ids.append(company.id)
    return env['mrp.bom'].search_count([
        ('product_tmpl_id', '=', prod.product_tmpl_id.id),
        ('company_id', 'in', company_ids),
    ])


# ============================================================
# [FIX 2] SÉMANTIQUE DES FILTRES "APPLIQUER AUX VARIANTES"
#   OU à l'intérieur d'un même attribut, ET entre attributs
# ============================================================

def _selected_values_by_attribute(selected_options):
    """
    { 'puissance': ['200w'], 'longueur de fil': ["cord 6'"], 'sortie wago': ['10'] }
    """
    mapping = {}
    for opt in selected_options:
        attr = _lower(opt['attribute'])
        val = _lower(opt['value'])
        if not attr or not val:
            continue
        if attr not in mapping:
            mapping[attr] = []
        if val not in mapping[attr]:
            mapping[attr].append(val)
    return mapping

def _all_selected_values(selected_by_attr):
    flat = []
    for attr in selected_by_attr:
        for val in selected_by_attr[attr]:
            if val not in flat:
                flat.append(val)
    return flat

def _bom_line_required_values(bom_line):
    """
    Regroupe les valeurs du filtre de la ligne de BoM par nom d'attribut.
    Les valeurs dont l'attribut est introuvable (PTAV orphelin) sont
    placées sous la clé spéciale '' pour être évaluées de façon permissive.
    """
    required = {}
    for v in bom_line.bom_product_template_attribute_value_ids:
        attr = ''
        val = ''

        if v.attribute_line_id and v.attribute_line_id.attribute_id:
            attr = _lower(v.attribute_line_id.attribute_id.name)
        elif v.product_attribute_value_id and v.product_attribute_value_id.attribute_id:
            # Repli : le PTAV a perdu son attribute_line_id
            attr = _lower(v.product_attribute_value_id.attribute_id.name)

        if v.product_attribute_value_id:
            val = _lower(v.product_attribute_value_id.name)
        else:
            val = _lower(v.name)

        if not val:
            continue

        if attr not in required:
            required[attr] = []
        if val not in required[attr]:
            required[attr].append(val)

    return required

def _bom_line_matches_selection(bom_line, selected_by_attr, flat_selected):
    """
    Aucune valeur de filtre  -> ligne toujours incluse
    Pour chaque attribut du filtre : au moins UNE de ses valeurs doit
    faire partie des valeurs sélectionnées pour cet attribut (OU).
    Tous les attributs du filtre doivent être satisfaits (ET).
    """
    required = _bom_line_required_values(bom_line)
    if not required:
        return True

    for attr in required:
        allowed = required[attr]

        if attr:
            chosen = selected_by_attr.get(attr, [])
        else:
            # Attribut non résolu : on compare à l'ensemble des valeurs choisies
            chosen = flat_selected

        matched = False
        for c in chosen:
            if c in allowed:
                matched = True
                break

        if not matched:
            return False

    return True

def _get_bom_components_for_line(line, company=False):
    product = line.product_id
    bom = _bom_for_product(product, company)

    line_option_data = _get_line_selected_options(line)
    selected_options = line_option_data['options']

    if not bom:
        return {
            'bom': False,
            'components': [],
            'options': selected_options,
        }

    selected_by_attr = _selected_values_by_attribute(selected_options)
    flat_selected = _all_selected_values(selected_by_attr)

    components = []
    excluded = []

    for bom_line in bom.bom_line_ids:
        if not bom_line.product_id:
            continue

        if _bom_line_matches_selection(bom_line, selected_by_attr, flat_selected):
            components.append({
                'product': bom_line.product_id,
                'qty': bom_line.product_qty,
                'uom': bom_line.product_uom_id.name if bom_line.product_uom_id else '',
            })
        else:
            excluded.append(_code(bom_line.product_id) or _name(bom_line.product_id))

    return {
        'bom': bom,
        'components': components,
        'options': selected_options,
        'excluded': excluded,
    }


# ============================================================
# GROUPE
# ============================================================

def _init_group_data():
    return {
        'code_moulure_standard': '',
        'code_moulure_reduit': '',
        'code_diffuseur_standard': '',
        'code_diffuseur_reduit': '',
        'code_fil_standard': '',
        'code_fil_reduit': '',
        'quantite_fil': '',
        'code_led_standard': '',
        'code_led_reduit': '',
        'code_driver_standard': '',
        'code_driver_reduit': '',
        'quantite_driver': '',
        'code_embout_standard': '',
        'quantite_embout': '',
        'wago': '',
        'sortie_special': '',
        'cord': '',
        'assemblage': '',
        'debug_lines': [],
        'warnings': [],
    }

def _apply_simple_product_to_group(prod, qty, group_data, source_label):
    std_code = _code(prod)
    name = _name(prod)

    group_data['debug_lines'].append(
        source_label + ' | ' + (std_code or '(sans code)') + ' | ' + name + ' | Qté ' + str(qty)
    )

    if prod.id == ASSEMBLAGE_PRODUCT_ID:
        group_data['assemblage'] = 'Oui'

    if _is_wago(prod) and not group_data['wago']:
        group_data['wago'] = std_code or name

    if _is_sortie_speciale(prod) and not group_data['sortie_special']:
        group_data['sortie_special'] = std_code or name

    if _is_cord(prod) and not group_data['cord']:
        group_data['cord'] = std_code or name

    if _is_embout(prod):
        group_data['code_embout_standard'] = std_code
        group_data['quantite_embout'] = qty

    elif _is_moulure(prod):
        _apply_moulure_and_virtual_diffuseur(prod, group_data)

    elif _is_diffuseur(prod):
        group_data['code_diffuseur_standard'] = std_code
        group_data['code_diffuseur_reduit'] = _extract_diffuseur_reduced(prod)

    elif _is_fil(prod):
        group_data['code_fil_standard'] = std_code
        group_data['code_fil_reduit'] = _extract_fil_reduced(std_code)
        group_data['quantite_fil'] = qty

    elif _is_led(prod):
        group_data['code_led_standard'] = std_code
        group_data['code_led_reduit'] = _extract_led_reduced(std_code)

    elif _is_driver(prod):
        group_data['code_driver_standard'] = std_code
        group_data['code_driver_reduit'] = std_code
        group_data['quantite_driver'] = qty

def _apply_bom_product_to_group(line, group_data, company=False):
    line_qty = line.product_uom_qty

    bom_data = _get_bom_components_for_line(line, company)
    components = bom_data['components']
    options = bom_data['options']
    bom = bom_data['bom']

    # Traçabilité (auparavant absente pour les produits avec BoM)
    group_data['debug_lines'].append(
        'BoM ' + ((bom and bom.display_name) or '(aucune)')
        + ' | société ' + ((bom and bom.company_id and bom.company_id.name) or 'partagée')
        + ' | ' + str(len(components)) + ' composant(s) retenu(s)'
    )
    for comp in components:
        group_data['debug_lines'].append(
            '   + ' + (_code(comp['product']) or _name(comp['product'])) + ' | Qté ' + str(comp['qty'])
        )

    longueur_fil = _find_option_value_multi(options, ['longueur de fil', 'wire length'])
    if longueur_fil:
        group_data['quantite_fil'] = longueur_fil

    assemblage_value = _get_assemblage_value(options)
    if assemblage_value:
        group_data['assemblage'] = assemblage_value

    for comp in components:
        comp_prod = comp['product']
        comp_qty = comp['qty']
        comp_code = _code(comp_prod)
        comp_name = _name(comp_prod)

        if _is_wago(comp_prod) and not group_data['wago']:
            group_data['wago'] = comp_code or comp_name

        if _is_sortie_speciale(comp_prod) and not group_data['sortie_special']:
            group_data['sortie_special'] = comp_code or comp_name

        if _is_cord(comp_prod) and not group_data['cord']:
            group_data['cord'] = comp_code or comp_name

        if _is_embout(comp_prod):
            group_data['code_embout_standard'] = comp_code
            group_data['quantite_embout'] = line_qty

        elif _is_moulure(comp_prod):
            _apply_moulure_and_virtual_diffuseur(comp_prod, group_data)

        elif _is_diffuseur(comp_prod):
            group_data['code_diffuseur_standard'] = comp_code
            group_data['code_diffuseur_reduit'] = _extract_diffuseur_reduced(comp_prod)

        elif _is_fil(comp_prod):
            group_data['code_fil_standard'] = comp_code
            group_data['code_fil_reduit'] = _extract_fil_reduced(comp_code)
            if not group_data['quantite_fil']:
                group_data['quantite_fil'] = comp_qty

        elif _is_led(comp_prod):
            group_data['code_led_standard'] = comp_code
            group_data['code_led_reduit'] = _extract_led_reduced(comp_code)

        elif _is_driver(comp_prod):
            group_data['code_driver_standard'] = comp_code
            group_data['code_driver_reduit'] = comp_code
            group_data['quantite_driver'] = comp_qty * line_qty

def _analyze_group(batch_lines, company=False):
    group_data = _init_group_data()

    for line in batch_lines:
        prod = line.product_id
        qty = line.product_uom_qty

        if not prod:
            continue

        # Priorité à la BoM — si une BoM existe, descendre dans les composants
        bom = _bom_for_product(prod, company)
        if bom:
            # Alerte si plusieurs nomenclatures visibles pour ce produit
            if _count_boms_for_product(prod, company) > 1:
                msg = 'Plusieurs nomenclatures actives pour ' + (_code(prod) or _name(prod))
                if msg not in group_data['warnings']:
                    group_data['warnings'].append(msg)
            _apply_bom_product_to_group(line, group_data, company)
        else:
            _apply_simple_product_to_group(prod, qty, group_data, 'Ligne simple')

    return group_data


# ============================================================
# FORMAT ETIQUETTE
# ============================================================

def _to_inches_text(value):
    if value in [False, None, '']:
        return '...'

    if isinstance(value, (int, float)):
        inches = int(value * 12)
        return str(inches) + '"'

    txt = str(value).strip()
    if not txt:
        return '...'

    txt = txt.replace(' ', '')

    if txt.endswith("'"):
        number_txt = txt[:-1]
        try:
            feet = float(number_txt)
            inches = int(feet * 12)
            return str(inches) + '"'
        except:
            return '...'

    try:
        feet = float(txt)
        inches = int(feet * 12)
        return str(inches) + '"'
    except:
        return '...'

def _ellipsis():
    return '...'

def _bouchon_text(group_data, batch_lines):
    # Méthode 1 : embout détecté via composants BoM
    if group_data['code_embout_standard']:
        return 'EC'

    # Méthode 2 : produit simple dans le batch avec x_studio_sous_categorie
    for line in batch_lines:
        prod = line.product_id
        if not prod:
            continue
        sous_cat = _get_sous_categorie(prod)
        if sous_cat == 'bouchon':
            return 'EC'
        if sous_cat == 'connecteur':
            return 'CON'

    return ''

def _reduce_wago_code(code_txt):
    txt = (code_txt or '').upper()
    if 'WAGO-' in txt:
        pos = txt.find('WAGO-')
        return txt[pos:]
    return txt

def _build_driver_connector_line(driver_code, cord_code):
    txt = ''
    if '30W' in driver_code or '60W' in driver_code:
        txt = 'CON-S201'
    else:
        txt = 'CON-S202'
    if cord_code:
        txt += ' / ' + cord_code
    txt += ' / WAGO-1+1'
    return txt

def _build_sortie_line(group_data):
    """
    Construit la ligne de sortie du transformateur gradable universel :
    - sortie WAGO classique (2,3,5,10,1+1)          -> code wago réduit
    - nouvelle sortie DIV-DUPONT / CON-DUPONT-FEM    -> 'WAGO-221-2 / <option>'
    - rien de trouvé                                 -> 'WAGO-...'
    """
    if group_data['sortie_special']:
        return 'WAGO-221-2 / ' + group_data['sortie_special']
    if group_data['wago']:
        return _reduce_wago_code(group_data['wago'])
    return 'WAGO-...'

def _build_boitier_line(cord_code):
    """
    Construit la ligne boîtier pour le transformateur direct.
    Le cordon (s'il existe) est accolé sur la même ligne.
    """
    txt = 'BOITIER-TRANS-DIR-200/350'
    if cord_code:
        txt += ' / ' + cord_code
    return txt

def _fmt_qty(value, default_text='...'):
    if value in [False, None, '']:
        return default_text
    txt = str(value).strip()
    if not txt:
        return default_text
    if txt.endswith('.0'):
        return txt[:-2]
    return txt

def _starts_with_dash_note(txt):
    txt = (txt or '').strip()
    return txt.startswith('-')

def _parse_dash_sections(note_text):
    txt = (note_text or '').strip()
    if not txt:
        return []
    if not txt.startswith('-'):
        return []
    raw_parts = txt.split('-')
    sections = []
    for part in raw_parts:
        p = (part or '').strip()
        if p:
            sections.append(p)
    return sections

def _build_dash_label_lines_ruban_or_assemblage(sections):
    lines = []
    for sec in sections:
        parts = sec.split('*')
        if len(parts) >= 3:
            qty_txt = parts[0].strip() or '...'
            fil_txt = parts[1].strip() or '...'
            flex_txt = parts[2].strip() or '...'
            lines.append(qty_txt + ' X ' + fil_txt + '" FIL + ' + flex_txt + '" FLEX')
        else:
            lines.append(sec)
    return lines

def _build_dash_label_lines_moulure(sections):
    lines = []
    for sec in sections:
        parts = sec.split('*')
        if len(parts) >= 2:
            qty_txt = parts[0].strip() or '...'
            moul_txt = parts[1].strip() or '...'
            lines.append(qty_txt + ' X ' + moul_txt + '" MOUL')
        else:
            lines.append(sec)
    return lines

def _build_driver_label_lines(group_data):
    """
    Génère les lignes d'étiquette spécifiques au transformateur (CAS 4).
    Retourne None si le code driver ne correspond à aucun modèle connu,
    afin de laisser le fallback (moulure/ruban) prendre le relai.
    """
    code_driver = group_data['code_driver_standard']
    qty_driver = group_data['quantite_driver']
    cord_code = group_data['cord']
    assemblage = group_data['assemblage']

    lines = []
    if assemblage == 'Oui':
        lines.append('ASSEMBLAGE COMPLET')

    if 'TRANS-GRAD-UNI' in code_driver:
        qty_txt = _fmt_qty(qty_driver, '1')
        lines.append(qty_txt + ' X ' + code_driver)
        lines.append(_build_driver_connector_line(code_driver, cord_code))
        lines.append(_build_sortie_line(group_data))
        return lines

    if 'TRANS-DIR' in code_driver:
        qty_txt = _fmt_qty(qty_driver, '1')
        lines.append(qty_txt + ' X ' + code_driver)
        lines.append(_build_boitier_line(cord_code))
        if group_data['sortie_special']:
            lines.append(group_data['sortie_special'])
        return lines

    return None

def _build_label_text(group_data, batch_lines):
    code_moul = group_data['code_moulure_standard']
    code_moul_red = group_data['code_moulure_reduit']
    code_diff_red = group_data['code_diffuseur_reduit']
    code_fil_red = group_data['code_fil_reduit']
    code_led = group_data['code_led_standard']
    code_led_red = group_data['code_led_reduit']
    code_driver = group_data['code_driver_standard']
    qty_embout = group_data['quantite_embout']
    assemblage = group_data['assemblage']
    bouchon = _bouchon_text(group_data, batch_lines)
    fil_inches = _to_inches_text(group_data['quantite_fil'])

    # CAS 4 : DRIVER (transformateur)
    if code_driver:
        driver_lines = _build_driver_label_lines(group_data)
        if driver_lines is not None:
            return '\n'.join(driver_lines)

    lines = []

    # CAS 1 : RUBAN SEUL
    if not code_moul and code_led:
        line1 = (code_led_red or _ellipsis()) + ' / ' + (code_fil_red or _ellipsis())
        line2 = _ellipsis() + ' X ' + _ellipsis() + '" FIL + ' + _ellipsis() + '" FLEX'
        return line1 + '\n' + line2

    # CAS 2 : MOULURE SEULE
    if code_moul and not code_led:
        suffix = (' / ' + bouchon) if bouchon else ''
        line1 = (code_moul_red or _ellipsis()) + ' / ' + (code_diff_red or _ellipsis()) + suffix
        line2 = _ellipsis() + ' X ' + _ellipsis() + '" MOUL'
        return line1 + '\n' + line2

    # CAS 3 : MOULURE + RUBAN
    if code_moul and code_led:
        if assemblage == 'Oui':
            lines.append('ASSEMBLAGE COMPLET')
        lines.append((code_moul_red or _ellipsis()) + ' / ' + (code_diff_red or _ellipsis()) + ' / ' + (bouchon or ''))
        lines.append((code_led_red or _ellipsis()) + ' / ' + (code_fil_red or _ellipsis()))
        qty_txt = _fmt_qty(qty_embout)
        lines.append(qty_txt + ' X ' + (fil_inches or _ellipsis()) + ' FIL + ' + _ellipsis() + '" FLEX')
        return '\n'.join(lines)

    lines.append('ÉTIQUETTE INCOMPLÈTE')
    lines.append((code_moul_red or _ellipsis()) + ' / ' + (code_led_red or _ellipsis()) + ' / ' + (code_fil_red or _ellipsis()))
    return '\n'.join(lines)

def _build_label_text_from_existing_dash_note(group_data, existing_note_text, batch_lines):
    sections = _parse_dash_sections(existing_note_text)
    if not sections:
        return _build_label_text(group_data, batch_lines)

    code_moul = group_data['code_moulure_standard']
    code_moul_red = group_data['code_moulure_reduit']
    code_diff_red = group_data['code_diffuseur_reduit']
    code_led = group_data['code_led_standard']
    code_led_red = group_data['code_led_reduit']
    code_fil_red = group_data['code_fil_reduit']
    assemblage = group_data['assemblage']
    bouchon = _bouchon_text(group_data, batch_lines)

    lines = []

    # DRIVER : inchangé (les notes en tirets ne s'appliquent pas aux transformateurs)
    if group_data['code_driver_standard']:
        return _build_label_text(group_data, batch_lines)

    # CAS 1 : RUBAN SEUL
    if not code_moul and code_led:
        lines.append((code_led_red or _ellipsis()) + ' / ' + (code_fil_red or _ellipsis()))
        dash_lines = _build_dash_label_lines_ruban_or_assemblage(sections)
        for l in dash_lines:
            lines.append(l)
        return '\n'.join(lines)

    # CAS 2 : MOULURE SEULE
    if code_moul and not code_led:
        suffix = (' / ' + bouchon) if bouchon else ''
        lines.append((code_moul_red or _ellipsis()) + ' / ' + (code_diff_red or _ellipsis()) + suffix)
        dash_lines = _build_dash_label_lines_moulure(sections)
        for l in dash_lines:
            lines.append(l)
        return '\n'.join(lines)

    # CAS 3 : MOULURE + RUBAN
    if code_moul and code_led:
        if assemblage == 'Oui':
            lines.append('ASSEMBLAGE COMPLET')
        lines.append((code_moul_red or _ellipsis()) + ' / ' + (code_diff_red or _ellipsis()) + ' / ' + (bouchon or ''))
        lines.append((code_led_red or _ellipsis()) + ' / ' + (code_fil_red or _ellipsis()))
        dash_lines = _build_dash_label_lines_ruban_or_assemblage(sections)
        for l in dash_lines:
            lines.append(l)
        return '\n'.join(lines)

    return _build_label_text(group_data, batch_lines)


# ============================================================
# INSERTION / REMPLACEMENT DE LA NOTE
# ============================================================

def _find_next_line_after_batch(order, batch_lines):
    if not batch_lines:
        return False

    all_lines = _sorted_lines(order)
    last_batch_line = batch_lines[-1]
    found = False

    for line in all_lines:
        if found:
            return line
        if line.id == last_batch_line.id:
            found = True

    return False

def _replace_or_create_note_after_batch(order, batch_lines, group_data):
    if not batch_lines:
        return False

    next_line = _find_next_line_after_batch(order, batch_lines)

    existing_note_text = ''
    if next_line and next_line.display_type == 'line_note':
        existing_note_text = next_line.name or ''

    if _starts_with_dash_note(existing_note_text):
        note_text = _build_label_text_from_existing_dash_note(group_data, existing_note_text, batch_lines)
    else:
        note_text = _build_label_text(group_data, batch_lines)

    if next_line and next_line.display_type == 'line_note':
        next_line.write({'name': note_text})
        return next_line

    last_batch_line = batch_lines[-1]
    vals = {
        'order_id': order.id,
        'display_type': 'line_note',
        'name': note_text,
        'sequence': last_batch_line.sequence + 1,
    }
    return env['sale.order.line'].create(vals)


# ============================================================
# EXECUTION
# ============================================================

orders = records
if not orders:
    orders = env['sale.order'].browse(env.context.get('active_ids', []))

for order in orders:
    result = _get_batch_lines(order)

    if result['status'] == 'error':
        order.message_post(
            body=result['message'],
            body_is_html=True,
            message_type='comment',
            subtype_xmlid='mail.mt_note',
        )
        continue

    batch_lines = result['lines']

    if not batch_lines:
        order.message_post(
            body="Aucune ligne produit trouvée dans la sélection.",
            body_is_html=True,
            message_type='comment',
            subtype_xmlid='mail.mt_note',
        )
        continue

    # [FIX 1] la société du devis pilote la recherche de nomenclature
    group_data = _analyze_group(batch_lines, order.company_id)
    note_line = _replace_or_create_note_after_batch(order, batch_lines, group_data)

    body = "<b>Étiquette générée</b><br/><pre>%s</pre>" % ((note_line and note_line.name) or '')

    if group_data['warnings']:
        body += "<br/><b>Avertissements :</b><ul>"
        for w in group_data['warnings']:
            body += "<li>%s</li>" % w
        body += "</ul>"

    order.message_post(
        body=body,
        body_is_html=True,
        message_type='comment',
        subtype_xmlid='mail.mt_note',
    )
